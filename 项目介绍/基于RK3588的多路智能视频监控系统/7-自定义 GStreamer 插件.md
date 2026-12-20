# 第七课：自定义 GStreamer 插件、多线程异步推理与多路任务调度

**预计学习时间：50～60 分钟**

这一节是整个项目中最能体现你 **C++、Linux 多线程、资源管理和软件架构设计能力**的一节。

前几节涉及的 MPP、RGA、RKNN 都是 Rockchip 提供的硬件能力及软件接口。而如何将这些硬件组织起来，构建一个能够稳定运行的多路视频分析系统，就需要我们自己进行软件设计。

对应简历第二条：

> 自定义 GStreamer 插件，利用 RGA 实现图像预处理与检测框绘制，部署 YOLOv8 模型至 NPU，结合多线程任务调度实现多路异步目标检测。

以及第四条：

> 针对多路视频处理中的资源竞争与管线阻塞问题，优化任务调度及资源释放机制，实现四路 1080P 视频连续稳定运行 8 小时。

本节会直接结合项目真实源码进行讲解，涉及四个主要文件：

|文件|职责|
|---|---|
|[plugins.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/plugins.cpp)|自定义 GStreamer 元素|
|[runtime.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/runtime.cpp)|推理运行环境、任务封装与结果发布|
|[core.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/core.cpp)|多线程调度、结果缓存及有效性判断|
|[meta.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/meta.cpp)|自定义视频帧元数据|

现阶段先理解设计思路，不要求记忆全部源码。

---

# 一、首先提出问题：如何将 AI 检测接入视频管线？

经过前面几节的学习，我们已经能够完成两个功能。

第一个功能是通过 GStreamer 获取视频：

```
摄像头 → MPP解码 → NV12视频帧 → 显示
```

第二个功能是通过 RKNN 对一张图像进行目标检测：

```
Result result = engine.infer(frame);
```

现在需要将两个功能结合起来。

最容易想到的方法是什么？

## 1. 方案一：直接串行处理

```
while (running) {
    // 获取视频帧
    Frame frame = camera.capture();

    // 图像预处理
    Image input = preprocess(frame);

    // NPU推理
    Result result = inference(input);

    // 后处理
    auto boxes = postprocess(result);

    // 绘制检测框
    draw_boxes(frame, boxes);

    // 显示
    display(frame);
}
```

这是一个非常直观的视频检测程序。

假设每一步耗时如下：

|处理阶段|假设耗时|
|---|--:|
|获取并准备视频帧|5 ms|
|RGA 预处理|3 ms|
|RKNN 推理|25 ms|
|CPU 后处理|8 ms|
|RGA 画框|3 ms|
|提交显示|2 ms|
|合计|46 ms|

那么完全串行执行时，理论处理帧率约为：

\[ FPS=\frac{1000}{46}\approx21.7 \]

而摄像头输入可能是 30 fps。

这意味着每秒都会产生无法及时处理的视频帧。

如果某次 NPU 推理因为资源竞争突然耗时 100 ms：

```
正常情况下：

Frame1 → Frame2 → Frame3 → Frame4

推理发生延迟：

Frame1 → Frame2 ─────────────→ Frame3 → Frame4
                 等待100ms
```

用户就可能观察到视频卡顿。

在多路视频情况下，这类问题会更加明显。

---

## 2. 方案二：在推理元素前增加 queue

上一天我们学过，GStreamer 使用 `queue` 可以创建新的线程边界。

因此可以设计成：

```
摄像头 → 解码 → queue → AI检测 → 画框 → 显示
```

对应线程关系：

```
线程1                     线程2

采集 → 解码 → 队列 ─────→ 推理 → 画框 → 显示
```

这样采集和推理能够并行执行。

这个方案有一定帮助。

但是还有一个问题：

**显示模块仍然位于 AI 推理模块之后，每一张显示出来的画面依然要等待对应的 AI 推理完成。**

假设：

```
采集速度：30 fps

AI处理能力：15 fps
```

那么：

```
输入：30 fps

输出：最多约15 fps
```

即使将队列设置为丢弃旧帧，也只能降低积压，无法让后面的同步推理模块每秒处理 30 帧。

所以，单纯增加一个 `queue` 并不能满足我们的目标。

---

## 3. 方案三：将视频处理与 AI 推理解耦

这是我们项目最终采用的设计。

```
                  视频输入
                     │
                     ▼
                  evinfer
                     │
          ┌──────────┴──────────┐
          │                     │
          │              提交异步推理任务
          │                     │
          │                     ▼
          │                RGA预处理
          │                     │
          │                     ▼
          │                 NPU推理
          │                     │
          │                     ▼
          │                CPU后处理
          │                     │
          │                     ▼
          │               最新结果缓存
          │                     │
          ▼                     │
         evosd ←────────────────┘
          │
          ▼
        画框
          │
          ▼
     显示与编码推流
```

核心思想：

- 视频线程持续处理画面。
- AI 推理交给独立工作线程。
- 视频线程提交任务后无需等待推理结果。
- 画框时读取最近一次有效的检测结果。
- 检测结果过旧时清除检测框。

这样就允许：

```
视频输出：25 fps

AI检测：11 次/秒
```

两者以不同的频率工作。

这就是本项目所说的**异步目标检测**。

---

# 二、视频帧率与 AI 检测频率为什么可以不同？

假设一条视频流为 25 fps。

```
每帧间隔 = 1000 / 25 = 40 ms
```

假设 AI 每秒检测 10 次。

```
检测周期 = 1000 / 10 = 100 ms
```

单次检测需要 30 ms。

那么视频帧和 AI 推理任务将会这样执行：

|时间|视频帧|AI 任务|当前可以使用的检测结果|
|--:|---|---|---|
|0 ms|Frame 1|提交 Frame 1|暂无|
|30 ms|—|Frame 1 完成|Frame 1|
|40 ms|Frame 2|—|Frame 1|
|80 ms|Frame 3|—|Frame 1|
|120 ms|Frame 4|提交 Frame 4|Frame 1|
|150 ms|—|Frame 4 完成|Frame 4|
|160 ms|Frame 5|—|Frame 4|
|200 ms|Frame 6|提交 Frame 6|Frame 4|
|230 ms|—|Frame 6 完成|Frame 6|
|240 ms|Frame 7|—|Frame 6|

图示：

```
时间(ms)    0      40     80    120    160    200    240
            │       │      │      │      │      │      │

视频线程    F1      F2     F3     F4     F5     F6     F7
            │                     │             │
            ▼                     ▼             ▼
AI线程     [推理1]                [推理4]       [推理6]
                │                     │             │
                ▼                     ▼             ▼
结果缓存        R1                    R4            R6

画框结果    无      R1     R1     R1     R4     R4     R6
```

这样即使 AI 每秒只检测 10 次，视频依然可以保持 25 fps。

### 这种设计有什么缺点？

检测框可能对应稍早一些的画面。

例如：

```
Frame 100：人位于 x=300

Frame 101：人位于 x=310

Frame 102：人位于 x=320
```

如果 Frame 102 绘制的仍然是 Frame 100 的检测结果，那么检测框可能落后 20 个像素。

对于运动较慢的人员监控，这可能可以接受。

对于高速运动目标，例如快速行驶的汽车，就可能出现明显的检测框滞后。

所以必须控制检测结果的新鲜度。

我们项目设置：

```
result-ttl-ms=200
```

当检测结果对应的源帧距离当前时间超过 200 ms，就不再选用该结果进行绘制。

这个设计后面会结合真实代码进行分析。

---

# 三、为什么要自定义 GStreamer 插件？

在第一天我们已经介绍了 GStreamer 中的两个特殊元素：

```
appsink：将管线中的数据交给应用程序

appsrc：让应用程序向管线中输入数据
```

因此我们完全可以设计成：

```
GStreamer 管线A
摄像头 → 解码 → appsink
                   │
                   ▼
              C++应用程序
              图像处理
              AI目标检测
              检测框绘制
                   │
                   ▼
GStreamer 管线B
appsrc → 编码 → RTSP
```

这是很多初学者进行 GStreamer AI 项目开发时采用的方法。

它的优点是容易理解，应用层处理逻辑比较直观。

但如果有多路视频，这种方式可能需要在应用程序中额外处理：

- 两条管线之间的连接。
- 视频格式传递。
- 缓冲区所有权。
- 时间戳同步。
- 背压和排队。
- 错误处理。
- 管线状态管理。

因此我们选择将核心 AI 分析和画框能力封装为 GStreamer 自定义元素。

```
摄像头
   │
   ▼
解码器
   │
   ▼
evinfer
   │
   ▼
evosd
   │
   ▼
编码器
   │
   ▼
RTSP推流
```

这样可以像使用 `videoconvert`、`mppvideodec` 一样使用自己的功能模块。

例如：

```
... ! evinfer channel-id=0 infer-fps=11 \
    ! evosd \
    ! ...
```

这里的 `evinfer` 和 `evosd` 就是我们项目中的自定义元素。

需要注意，我们仍然在视频墙跨管线传输时使用 `appsink/appsrc`。两种方法适用于不同的模块边界。

---

## 1. 本项目实现了哪些 GStreamer 元素？

实际工程中包含一个自定义插件动态库：

```
libgstedgevision.so
│
├── evinfer
│   ├── 视频帧标识
│   ├── 检测频率限制
│   ├── 提交异步推理任务
│   └── 添加帧元数据
│
├── evosd
│   ├── 获取最近检测结果
│   ├── 检查结果有效期
│   ├── 分配独立输出缓冲区
│   ├── 绘制ROI和检测框
│   └── 附加检测结果元数据
│
└── evdmabridge
    ├── 检查DMA-BUF内存
    ├── 检查图像内存布局
    └── 适配GPU导入格式
```

本节重点学习前两个。

第三个元素 `evdmabridge` 会在第八课结合 DMA-BUF 和 GPU 进行详细说明。

---

# 四、GStreamer 插件究竟是如何开发的？

## 1. GstBaseTransform 是什么？

GStreamer 提供了一些常用的元素基类。

|基类|用途|
|---|---|
|`GstBaseSrc`|实现数据源元素|
|`GstBaseSink`|实现数据消费元素|
|`GstBaseTransform`|实现输入到输出的数据处理元素|
|`GstVideoFilter`|实现视频图像过滤与变换|
|`GstAggregator`|实现多路数据聚合|

我们的三个元素都属于中间处理模块。

```
输入 GstBuffer
       │
       ▼
┌──────────────────┐
│  自定义处理元素   │
└──────────────────┘
       │
       ▼
输出 GstBuffer
```

因此项目主要使用：

```
GstBaseTransform
```

这个基类已经为我们提供了许多基础功能，例如：

- 输入输出 Pad 管理。
- Caps 协商。
- 缓冲区处理。
- 状态切换。
- 事件传递。
- 原地处理与独立输出处理机制。

开发者只需要实现相应的回调函数。

可以将它类比为你之前接触的 Linux 驱动框架。

例如开发字符设备驱动：

```
static struct file_operations my_fops = {
    .open = my_open,
    .read = my_read,
    .write = my_write,
    .release = my_release,
};
```

Linux 内核在需要时调用这些函数。

而 GStreamer 的元素开发也有类似的机制：

```
transform_class->set_caps = infer_caps;

transform_class->transform_ip = infer_frame;

transform_class->sink_event = infer_event;
```

GStreamer 在数据到来、格式协商或者事件发生时调用我们注册的回调。

这种由框架控制执行流程、由我们提供具体处理函数的设计，可以理解为控制反转。

相关基类说明：[GStreamer GstBaseTransform 官方文档](https://gstreamer.freedesktop.org/documentation/base/gstbasetransform.html)。

---

## 2. 自定义元素的基本结构

以我们项目中的 `evinfer` 为例。

```
struct InferState {
    GstCaps* caps = nullptr;

    unsigned channel = 0;

    uint64_t generation = 0;
    uint64_t sequence = 0;

    Nanoseconds next = 0;

    double fps = 10;
};
```

这个结构体保存每个分析元素独立的运行状态。

|成员|作用|
|---|---|
|`caps`|当前输入视频格式|
|`channel`|通道编号|
|`generation`|当前视频流代号|
|`sequence`|当前帧序号|
|`next`|下一次允许提交推理任务的时间|
|`fps`|目标检测频率|

接下来：

```
typedef struct {
    GstBaseTransform parent;
    InferState* s;
} EvInfer;
```

这就是元素的实例结构。

其中：

```
GstBaseTransform parent;
```

表示它继承自 GStreamer 的 `GstBaseTransform`。

由于 GStreamer 底层采用 C 语言和 GObject 对象系统，所以它的继承关系与 C++ 语法中的：

```
class EvInfer : public GstBaseTransform
```

表达方式不同。

再来看：

```
typedef struct {
    GstBaseTransformClass parent;
} EvInferClass;
```

这是元素的类结构。

最后：

```
G_DEFINE_TYPE(
    EvInfer,
    ev_infer,
    GST_TYPE_BASE_TRANSFORM
)
```

通过 GObject 提供的宏注册类型，并建立它与父类型的关系。

初次学习时，不需要深入研究这个宏展开后的所有实现，理解它负责建立对象类型和继承关系即可。

---

## 3. class_init 和 init 有什么区别？

GStreamer 自定义元素通常涉及两个初始化阶段。

```
ev_infer_class_init()
```

以及：

```
ev_infer_init()
```

### class_init：类初始化

负责设置这个类型共有的属性和回调。

例如：

```
static void ev_infer_class_init(
    EvInferClass* c)
{
    auto* g = G_OBJECT_CLASS(c);

    g->set_property = infer_set;
    g->get_property = infer_get;
    g->finalize = infer_finalize;

    auto* t = GST_BASE_TRANSFORM_CLASS(c);

    t->set_caps = infer_caps;
    t->transform_ip = infer_frame;
    t->sink_event = infer_event;
}
```

### init：实例初始化

每创建一个新的元素实例，就会初始化一个独立的运行状态。

简化表示：

```
static void ev_infer_init(EvInfer* self) {
    self->s = new InferState();

    gst_base_transform_set_in_place(
        GST_BASE_TRANSFORM(self),
        TRUE
    );
}
```

假设有三路摄像头：

```
EvInfer 类型
     │
     ├── evinfer实例0
     │      channel = 0
     │      sequence = 1050
     │
     ├── evinfer实例1
     │      channel = 1
     │      sequence = 1320
     │
     └── evinfer实例2
            channel = 2
            sequence = 880
```

每个实例拥有自己的通道编号和帧计数。

但它们会共享后面的 Runtime 和 NPU 工作池。

这一点非常重要。

---

## 4. 如何注册元素属性？

我们在管线中可以写：

```
evinfer channel-id=0 infer-fps=11
```

GStreamer 是怎么知道 `channel-id` 和 `infer-fps` 这两个参数的？

因为它们在类初始化时已经被注册。

项目真实代码：

```
g_object_class_install_property(
    g,
    1,
    g_param_spec_uint(
        "channel-id",
        "Channel",
        "Unique channel identity",
        0,
        1023,
        0,
        G_PARAM_READWRITE
    )
);
```

参数分别表示：

```
属性编号：1
属性名称：channel-id
属性类型：无符号整数
最小值：0
最大值：1023
默认值：0
权限：可读写
```

检测频率属性：

```
g_object_class_install_property(
    g,
    2,
    g_param_spec_double(
        "infer-fps",
        "Inference rate",
        "Maximum submissions per second",
        0,
        120,
        10,
        G_PARAM_READWRITE
    )
);
```

之后，当应用程序执行：

```
g_object_set(
    element,
    "channel-id", 2u,
    "infer-fps", 11.0,
    nullptr
);
```

GStreamer 会调用我们注册的 `set_property` 回调。

```
static void infer_set(
    GObject* o,
    guint id,
    const GValue* v,
    GParamSpec* p)
{
    auto* s = reinterpret_cast<EvInfer*>(o)->s;

    if (id == 1)
        s->channel = g_value_get_uint(v);

    else if (id == 2)
        s->fps = g_value_get_double(v);

    else
        G_OBJECT_WARN_INVALID_PROPERTY_ID(
            o, id, p);
}
```

这样就实现了从外部配置元素参数。

我们的程序进一步通过 INI 配置文件设置各个元素的参数。

```
INI配置文件
     │
     ▼
C++程序读取配置
     │
     ▼
构建GStreamer管线字符串
     │
     ▼
设置自定义元素属性
     │
     ▼
影响运行行为
```

---

## 5. 注册 Pad 与支持的图像格式

上一天我们已经学习了 Pad 和 Caps。

现在我们自己编写插件，也需要告诉 GStreamer：

> 我的模块可以接收什么数据？

项目中的实际定义：

```
static GstStaticPadTemplate raw_sink =
    GST_STATIC_PAD_TEMPLATE(
        "sink",
        GST_PAD_SINK,
        GST_PAD_ALWAYS,
        GST_STATIC_CAPS(
            "video/x-raw(ANY),"
            "format=(string)"
            "{NV12,YUY2,UYVY,RGB,BGR,BGRx}"
        )
    );
```

对应含义：

```
Pad名称：sink

方向：输入

生命周期：始终存在

数据类型：未压缩视频

支持格式：
NV12、YUY2、UYVY、RGB、BGR、BGRx
```

然后在类初始化时注册：

```
gst_element_class_add_static_pad_template(
    e,
    &raw_sink
);

gst_element_class_add_static_pad_template(
    e,
    &raw_src
);
```

只有经过格式协商，并且实际缓冲区布局符合实现要求后，才能执行相应的图像处理。

这里的 Caps 模板声明支持某种格式，并不表示任意厂家、任意内存布局的该格式都可以直接送给 RGA。

---

## 6. 注册整个插件

项目在 `plugins.cpp` 末尾通过类似下面的方式注册元素：

```
static gboolean plugin_init(GstPlugin* p) {

    return gst_element_register(
               p,
               "evinfer",
               GST_RANK_NONE,
               ev_infer_get_type()
           )
        && gst_element_register(
               p,
               "evosd",
               GST_RANK_NONE,
               ev_osd_get_type()
           )
        && gst_element_register(
               p,
               "evdmabridge",
               GST_RANK_NONE,
               ev_dma_get_type()
           );
}
```

编译后生成：

```
libgstedgevision.so
```

运行时通过：

```
export GST_PLUGIN_PATH=/userdata/edgevision/lib/gstreamer-1.0
```

让 GStreamer 能够找到项目插件。

调试时可以使用：

```
gst-inspect-1.0 evinfer
```

检查：

- 元素是否成功注册。
- 支持哪些图像格式。
- 有哪些输入输出 Pad。
- 有哪些可配置属性。

需要注意，单独通过 `gst-launch-1.0` 加载元素可以检查插件注册和部分处理行为，但完整 NPU 推理还依赖项目主程序建立的共享 Runtime。

---

# 五、transform_ip() 与 transform() 有什么区别？

这是自定义 GStreamer 插件开发中的核心知识点。

我们的两个元素恰好采用了不同的实现方式。

## 1. transform_ip：原地处理

函数形式：

```
GstFlowReturn transform_ip(
    GstBaseTransform* trans,
    GstBuffer* buffer
);
```

其中 IP 表示 In Place，即原地处理。

```
输入 GstBuffer
      │
      ▼
 transform_ip()
      │
      ▼
处理后的 GstBuffer
```

适合：

- 读取图像数据。
- 添加或修改元数据。
- 时间戳统计。
- 提交异步任务。
- 在具备写权限时直接修改数据。

本项目中的：

```
evinfer
```

采用这种模式。

因为它主要负责获取视频帧的引用、添加标识、提交检测任务。

它本身不需要生成一张新的输出图像。

需要注意，GStreamer 在缓冲区不可写时，仍可能根据基类的处理模式创建可写副本，因此使用 `transform_ip()` 本身并不保证底层永远零复制。

---

## 2. transform：输入输出分离

函数形式：

```
GstFlowReturn transform(
    GstBaseTransform* trans,
    GstBuffer* inbuf,
    GstBuffer* outbuf
);
```

处理过程：

```
输入 GstBuffer A
        │
        ▼
   transform()
        │
        ▼
输出 GstBuffer B
```

适合：

- 图像格式转换。
- 图像缩放。
- 图像滤镜。
- 需要独立输出缓冲区的画框操作。

本项目中的：

```
evosd
```

采用输入输出分离的处理方式。

因为原始视频帧可能还正在被其他异步任务引用。

项目单独申请 DMA 输出缓冲区，由 RGA 将原始图像复制或转换到输出缓冲区B，再在B上绘制检测框。

---

## 3. 两个元素的对比

|项目|evinfer|evosd|
|---|---|---|
|核心回调|`transform_ip()`|`transform()`|
|主要功能|异步任务提交|获取检测结果并画框|
|是否主动分配新图像|否|是|
|是否修改原图像像素|否|否，写独立输出|
|是否需要等待 NPU|否|否|
|是否执行 RGA 画框|否|是|
|是否涉及元数据|是|是|

整个关系：

```
                 原始 GstBuffer A
                        │
                        ▼
                    evinfer
                        │
             ┌──────────┴─────────┐
             │                    │
             │             持有图像引用
             │                    │
             │               异步NPU任务
             │                    │
             ▼                    ▼
            evosd ←────────── 检测结果
             │
       独立输出缓冲区
             │
             ▼
        GstBuffer B
```

---

# 六、evinfer 插件是如何实现检测频率限制的？

这是我们正式进入项目核心软件设计的第一步。

实际函数位于 `plugins.cpp`：

```
static GstFlowReturn infer_frame(
    GstBaseTransform* b,
    GstBuffer* buf)
```

这是每一帧视频经过 `evinfer` 时都会调用的函数。

以下为对应源码的主要逻辑：

```
static GstFlowReturn infer_frame(
    GstBaseTransform* b,
    GstBuffer* buf)
{
    auto* s =
        reinterpret_cast<EvInfer*>(b)->s;

    Tag tag{
        s->channel,
        s->generation,
        ++s->sequence,
        GST_BUFFER_PTS(buf),
        now_ns()
    };

    auto* m = add_frame_meta(buf, tag);

    if (!m)
        return GST_FLOW_ERROR;

    auto r = runtime();

    if (r &&
        s->fps > 0 &&
        tag.ingress >= s->next) {

        const auto period =
            uint64_t(1e9 / s->fps);

        if (!s->next)
            s->next = tag.ingress;

        s->next += period;

        if (s->next < tag.ingress)
            s->next = tag.ingress + period;

        r->schedule(buf, s->caps, tag);
    }

    return GST_FLOW_OK;
}
```

我们分段分析。

---

## 1. 为每一帧生成身份标识

```
Tag tag{
    s->channel,
    s->generation,
    ++s->sequence,
    GST_BUFFER_PTS(buf),
    now_ns()
};
```

对应的数据结构可以理解为：

```
struct Tag {
    unsigned channel;

    uint64_t generation;

    uint64_t sequence;

    uint64_t pts;

    uint64_t ingress;
};
```

每一帧都有五项信息：

|字段|含义|
|---|---|
|`channel`|属于哪一路摄像头|
|`generation`|属于该通道哪一次视频流生命周期|
|`sequence`|当前生命周期中的第几帧|
|`pts`|视频媒体显示时间戳|
|`ingress`|该帧进入分析模块的单调时钟时间|

例如：

```
channel    = 2
generation = 5
sequence   = 1036
pts        = 41400000000
ingress    = 123456789000
```

可以理解为：

> 这是第2路通道、第5代视频流中的第1036帧。

后面会发现，这几个信息是异步推理结果正确匹配的基础。

---

## 2. 为什么同时使用 PTS 和 ingress？

这两个都是时间戳，很容易混淆。

### PTS

```
GST_BUFFER_PTS(buf)
```

表示视频自身的媒体时间。

例如 25 fps 视频：

```
Frame1：0 ms
Frame2：40 ms
Frame3：80 ms
Frame4：120 ms
```

它主要用于：

- 播放节奏。
- 音视频同步。
- 媒体数据匹配。
- 编码前后的视频帧关联。

但当视频文件重新播放或者 RTSP 重新连接时，PTS 可能重新开始，或者发生跳变。

### ingress

项目使用：

```
std::chrono::steady_clock::now()
```

读取单调时钟。

对应项目实际代码：

```
Nanoseconds now_ns() {
    return std::chrono::duration_cast<
        std::chrono::nanoseconds>(
            std::chrono::steady_clock::now()
                .time_since_epoch()
        ).count();
}
```

单调时钟适合计算经过的时间。

它主要用于：

- 判断距离上次推理过去多久。
- 检查检测结果是否过期。
- 计算板内处理耗时。
- 检查是否长时间没有新帧。

为什么不用系统日期时间，例如 `time()`？

因为系统日期时间可能受到以下因素影响：

- NTP 校时。
- 用户手动修改时间。
- 系统时间初始化。

如果系统时间突然向前或向后调整，基于它计算的超时时间就可能出错。

所以项目在计算时间间隔时使用单调时钟。

---

## 3. 为什么不直接每隔两帧检测一次？

假设视频输入为 30 fps。

每三帧检测一次：

```
30 / 3 = 10 次/秒
```

很好。

现在换成 25 fps：

```
25 / 3 ≈ 8.33 次/秒
```

如果摄像头因为暗光降低到 15 fps：

```
15 / 3 = 5 次/秒
```

检测频率就变得不可控。

而且项目中的真实摄像头帧率不同：

```
L01：约 26.81 fps

CSI：约 30 fps

ZW：约 24.91 fps
```

所以采用基于时间的检测频率控制更加合理。

---

## 4. 计算检测周期

假设：

```
s->fps = 10;
```

每秒需要检测10次。

```
const auto period =
    uint64_t(1e9 / s->fps);
```

得到：

```
period = 100000000 ns

       = 100 ms
```

使用：

```
if (tag.ingress >= s->next)
```

判断当前帧是否已经到达下一次计划检测时间。

如果达到，就提交任务：

```
r->schedule(buf, s->caps, tag);
```

如果没达到，就继续传递当前视频帧。

---

## 5. 为什么使用 next += period？

这里有一个非常值得学习的工程细节。

简单的频率限制可能这样写：

```
if (now >= next) {

    submit();

    next = now + period;
}
```

看起来没问题。

假设我们的视频为 25 fps，帧间隔40 ms，检测周期100 ms。

```
视频帧到达时间：

0、40、80、120、160、200、240、280、320...
```

采用 `next = now + period`：

|当前时间|是否检测|下一次允许时间|
|--:|---|--:|
|0 ms|是|100 ms|
|40 ms|否|100 ms|
|80 ms|否|100 ms|
|120 ms|是|220 ms|
|160 ms|否|220 ms|
|200 ms|否|220 ms|
|240 ms|是|340 ms|
|280 ms|否|340 ms|
|320 ms|否|340 ms|
|360 ms|是|460 ms|

最终实际上每隔120 ms才进行一次检测。

```
1000 / 120 ≈ 8.33 次/秒
```

虽然配置的是10次/秒，但是每次都有额外的时间误差，并且误差不断积累。

### 项目中的做法

```
s->next += period;
```

按照原本计划的时间点推进。

|当前时间|是否检测|下一次计划时间|
|--:|---|--:|
|0 ms|是|100 ms|
|40 ms|否|100 ms|
|80 ms|否|100 ms|
|120 ms|是|200 ms|
|160 ms|否|200 ms|
|200 ms|是|300 ms|
|240 ms|否|300 ms|
|280 ms|否|300 ms|
|320 ms|是|400 ms|
|400 ms|是|500 ms|

现在检测间隔可能交替为：

```
120 ms、80 ms、120 ms、80 ms...
```

平均周期为：

```
100 ms
```

更接近目标检测频率。

这是一种利用绝对计划时间减少累计漂移的方法，在嵌入式周期任务调度中也非常常见。

### 如果视频突然卡住一秒呢？

项目还有如下判断：

```
if (s->next < tag.ingress)
    s->next = tag.ingress + period;
```

当任务已经明显落后于原计划时，重新设置下一次检测时间。

避免在恢复之后为了追赶之前的计划时间，连续提交大量已经没有意义的检测任务。

这也体现了实时系统的设计目标：

**优先处理当前有效的数据。**

---

# 七、GstMeta：如何让视频帧携带自己的业务信息？

上一天我们学过：

```
GstBuffer
├── GstMemory
├── PTS
├── DTS
├── Duration
└── GstMeta
```

GStreamer 内部已经定义了很多元数据类型。

例如 `GstVideoMeta` 用于描述视频平面、偏移和步长。

但我们的项目还需要传递：

- 通道编号。
- 视频流代号。
- 视频帧序号。
- 单调时间戳。
- 当前绘制使用的检测结果。

这些属于业务自定义信息。

因此项目实现了自己的 `GstMeta`。

## 1. 自定义 FrameMeta

简化结构如下：

```
struct FrameMeta {
    GstMeta meta;

    Tag tag;

    Result* result;
};
```

它附着在 GstBuffer 上。

```
GstBuffer
┌──────────────────────────┐
│ PTS                      │
│ DTS                      │
│ Duration                 │
├──────────────────────────┤
│ GstMemory                │──→ 实际图像
├──────────────────────────┤
│ FrameMeta                │
│                          │
│ channel    = 0           │
│ generation = 3           │
│ sequence   = 1024        │
│ ingress    = ...         │
│ result     = ...         │──→ 检测结果
└──────────────────────────┘
```

添加：

```
auto* m = add_frame_meta(buf, tag);
```

读取：

```
auto* m = frame_meta(buf);
```

这样下游的任意受支持模块在获取视频帧时，都可以读取对应的业务信息。

---

## 2. 为什么不能直接使用一个全局变量保存当前帧编号？

假设：

```
int current_frame = 0;
```

主线程处理 Frame 100：

```
current_frame = 100;

submit_inference(frame100);
```

此时推理任务可能仍在等待。

主线程继续处理后续帧：

```
current_frame = 101;
current_frame = 102;
current_frame = 103;
```

当 Frame 100 的推理任务完成后：

```
result.frame_id = current_frame;
```

结果却被标记为 Frame 103。

即使将这个变量改为：

```
std::atomic<int> current_frame;
```

也无法解决这个问题。

因为原子变量只能帮助保证读写操作的原子性，无法保证读取到的值一定属于当前处理的数据。

因此，必须在提交任务的时候，将该帧的身份信息与任务绑定。

也就是：

```
Tag tag = current_frame_tag;

submit([tag] {
    // 使用提交任务时保存的tag
});
```

---

## 3. 自定义 GstMeta 为什么还需要复制和释放回调？

项目在 `meta.cpp` 中使用：

```
gst_meta_register(
    frame_meta_api(),
    "EdgeVisionFrameMeta",
    sizeof(FrameMeta),
    init,
    free_meta,
    transform
);
```

注册了自定义元数据。

其中三个回调非常重要。

|回调|作用|
|---|---|
|`init`|初始化元数据|
|`free_meta`|释放元数据拥有的资源|
|`transform`|缓冲区复制等操作时处理元数据传递|

假设元数据中保存了：

```
Result* result;
```

如果复制 GstBuffer 时直接复制这个指针：

```
FrameMeta A ───┐
               ├──→ Result对象
FrameMeta B ───┘
```

两个对象析构时都执行：

```
delete result;
```

就可能发生 double free。

反过来，如果完全不处理元数据复制，则下游得到的新 GstBuffer 可能没有对应的检测结果。

因此项目在相应的元数据复制路径中，为检测结果创建独立副本，并在释放回调中释放该副本。

```
FrameMeta A ──→ Result A

FrameMeta B ──→ Result B
```

这里复制的是小规模的业务结果对象，原始图像内存是否共享由另外的 GstMemory 生命周期决定。

---

# 八、Runtime：三个推理线程是如何被所有视频通道共享的？

进入本节最核心的软件架构部分。

## 1. 项目中的对象关系

假设当前有四路视频和三个推理工作线程。

```
Channel0 → evinfer0 ─┐
Channel1 → evinfer1 ─┤
Channel2 → evinfer2 ─┼──→ Runtime
Channel3 → evinfer3 ─┘        │
                             │
               ┌─────────────┼──────────────┐
               ▼             ▼              ▼
           Scheduler       Engines        Latest
           任务调度器      推理引擎组      最新结果缓存
               │             │
               │       ┌─────┼─────┐
               │       ▼     ▼     ▼
               │      E0    E1    E2
               │       │     │     │
               ▼       ▼     ▼     ▼
             线程池   NPU0  NPU1  NPU2
```

我们可以将 Runtime 理解为整个 AI 子系统的运行管理对象。

它拥有：

- 多个推理引擎 `Engine`。
- 一个共享调度器 `Scheduler`。
- 一个最新结果缓存 `Latest`。
- 各通道的统计信息。
- 检测结果输出文件。

项目真实初始化逻辑：

```
if (!settings.model.empty()) {
    for (unsigned i = 0;
         i < settings.workers;
         ++i) {

        engines_.emplace_back(
            new Engine(settings, i)
        );
    }

    scheduler_ =
        std::make_unique<Scheduler>(
            settings.workers
        );
}
```

如果设置：

```
workers=3
```

就会创建：

```
Engine 0 → RKNN Context 0 → NPU Core 0

Engine 1 → RKNN Context 1 → NPU Core 1

Engine 2 → RKNN Context 2 → NPU Core 2
```

以及三个负责运行任务的工作线程。

四路、六路、八路视频都可以共享这套推理资源。

---

# 九、异步任务到底应该如何传递一张视频帧？

这是整个项目内存管理中最重要的部分之一。

假设我们需要将当前 `GstBuffer` 交给工作线程进行检测。

初学者可能会写出下面的代码：

```
void schedule(GstBuffer* buf) {

    thread_pool.submit([buf] {

        engine.infer(buf);

    });
}
```

这里使用了 Lambda 的值捕获：

```
[buf]
```

很多人会认为已经进行了值复制，所以安全。

实际上，这里只复制了指针数值，没有增加 `GstBuffer` 的引用计数。

可能发生：

```
视频线程                         工作线程

获取 GstBuffer
     │
提交异步任务 ─────────────────→ 等待执行
     │
transform_ip 返回
     │
GStreamer继续传递画面
     │
下游释放最后一个引用
     │
缓冲区归还内存池
     │
驱动复用这块内存
                                  开始执行推理
                                  读取旧地址
```

后果可能是：

- Use After Free。
- 对错误的视频帧进行检测。
- 图像数据被覆盖。
- 偶发线程崩溃。
- 内存池内部状态损坏。

上一天我们讲 V4L2 的 `QBUF/DQBUF` 时，也遇到过类似的问题。

核心原因都是异步使用者没有在正确的时间范围内持有资源。

---

## 1. 最直接的解决方法：增加引用计数

GStreamer 提供：

```
gst_buffer_ref(buf);
gst_buffer_unref(buf);
```

可以写成：

```
void schedule(GstBuffer* buf) {

    GstBuffer* saved = gst_buffer_ref(buf);

    thread_pool.submit([saved] {

        engine.infer(saved);

        gst_buffer_unref(saved);

    });
}
```

这样即使主视频管线释放了自己的引用，异步检测任务仍然持有一个有效引用。

```
GStreamer主流程 ────┐
                    ▼
                GstBuffer
                    ▲
异步推理任务 ───────┘

引用计数至少为2
```

主视频路径释放后：

```
异步推理任务 ───────→ GstBuffer

仍有有效引用
```

检测完成后，工作线程释放最后的引用，缓冲区才可以被回收。

看起来问题已经解决了。

但这里还有几个隐藏的风险：

- 如果 `infer()` 抛出异常，可能没有执行 `unref()`。
- 如果任务提交失败，可能没有释放引用。
- 如果任务在队列中被替换，可能永远不会执行 Lambda 内部的释放代码。
- 程序退出时，尚未执行的任务可能被直接清空。

这就是为什么我们的项目还需要引入 C++ RAII。

---

## 2. 使用 shared_ptr 接管 GstBuffer 引用

项目中的真实代码：

```
auto buffer =
    std::shared_ptr<GstBuffer>(
        gst_buffer_ref(b),
        gst_buffer_unref
    );
```

注意这个写法。

```
std::shared_ptr<GstBuffer>(
    指针,
    自定义删除器
);
```

普通情况下：

```
std::shared_ptr<MyClass> p(
    new MyClass()
);
```

当引用计数归零后，默认执行：

```
delete ptr;
```

但是 GstBuffer 由 GStreamer 管理，我们不能直接使用：

```
delete buffer;
```

必须使用：

```
gst_buffer_unref(buffer);
```

所以传入自定义删除器：

```
gst_buffer_unref
```

整个过程：

```
gst_buffer_ref(b)
       │
       ▼
获得一个额外GStreamer引用
       │
       ▼
交给shared_ptr管理
       │
       ▼
Lambda按值捕获shared_ptr
       │
       ▼
任务执行完成、被替换或被销毁
       │
       ▼
最后一个shared_ptr析构
       │
       ▼
自动调用gst_buffer_unref()
```

这就是 C++ 资源管理机制与 GStreamer 引用计数系统的结合。

### 为什么 shared_ptr 复制多次不会多次调用 unref？

因为这些复制出来的 `shared_ptr` 共享同一个控制块。

它们共同管理最开始取得的那一个 GStreamer 引用。

只有最后一个共享所有者析构时，才调用一次自定义删除器。

这里实际上存在两层引用计数：

```
C++ shared_ptr 引用计数
          │
          │ 最后一个所有者析构
          ▼
gst_buffer_unref()
          │
          ▼
GStreamer GstBuffer引用计数
          │
          │ 最后一个GStreamer引用释放
          ▼
缓冲区销毁或归还缓冲池
```

两者属于不同的资源管理层次。

这是本节非常值得在面试中主动提及的设计细节。

---

## 3. 为什么 GstCaps 也要增加引用？

项目中同时执行了：

```
auto caps =
    std::shared_ptr<GstCaps>(
        gst_caps_ref(c),
        gst_caps_unref
    );
```

因为异步任务处理图像时，还需要知道当时的：

- 输入图像分辨率。
- 图像格式。
- 相应的格式描述信息。

假设摄像头发生重新连接，管线协商出新的图像格式。

原来的推理任务可能还在等待执行。

如果它直接去读取当前最新的 Caps，就可能出现：

```
旧任务持有：1920×1080 图像

当前Caps：1280×720
```

然后程序就可能按照错误的图像格式和尺寸处理旧帧。

所以需要让任务同时持有：

```
GstBuffer
GstCaps
Tag
```

保证这三者对应的是同一张原始视频帧。

---

## 4. 项目的真实任务提交代码

```
void Runtime::schedule(
    GstBuffer* b,
    GstCaps* c,
    const Tag& t)
{
    if (!scheduler_)
        return;

    auto buffer =
        std::shared_ptr<GstBuffer>(
            gst_buffer_ref(b),
            gst_buffer_unref
        );

    auto caps =
        std::shared_ptr<GstCaps>(
            gst_caps_ref(c),
            gst_caps_unref
        );

    scheduler_->submit(
        t.channel,

        [this, buffer, caps, t]
        (unsigned worker) {

            auto result =
                engines_[worker]->infer(
                    buffer.get(),
                    caps.get(),
                    t
                );

            latest.publish(
                std::move(result)
            );
        }
    );
}
```

这里省略了实际代码中的超时检查、统计、JSONL 输出和异常处理。

重点理解：

```
[this, buffer, caps, t]
```

Lambda 将这个任务需要的资源和信息封装起来。

其中：

|捕获内容|用途|
|---|---|
|`this`|访问 Runtime 中的引擎和缓存|
|`buffer`|持有当前视频帧引用|
|`caps`|持有当前视频格式引用|
|`t`|保存当前帧身份与时序信息|

而：

```
(unsigned worker)
```

表示该任务真正被某个工作线程取出执行时，再由调度器告诉它应该使用哪一个 Engine。

例如：

```
engines_[0]->infer(...);
engines_[1]->infer(...);
engines_[2]->infer(...);
```

注意，Lambda 捕获 `this` 并不会自动延长 Runtime 的生命周期，因此程序退出时还需要保证所有工作线程执行结束后，才能销毁 Runtime 管理的资源。

---

# 十、核心算法：为什么普通 FIFO 任务队列不适合本项目？

假设我们使用一个传统线程池：

```
std::queue<Task> tasks;
```

新任务到达后：

```
tasks.push(task);
```

工作线程从队首取出任务：

```
Task task = tasks.front();

tasks.pop();

task();
```

这是一种标准的先进先出队列。

但是对于实时监控系统，它存在两个主要问题。

## 1. 问题一：任务积压导致检测结果越来越旧

假设：

```
四路视频

每路提交20次检测/秒

总提交量 = 80次/秒

实际处理能力 = 50次/秒
```

那么每秒就积压：

```
80 - 50 = 30个任务
```

运行10秒后：

```
积压300个任务
```

如果每个任务持有一帧1080p NV12图像的引用，按紧密排列图像估算：

```
300 × 3.11 MB ≈ 933 MB
```

实际系统中的解码缓冲池可能先被耗尽，导致解码器和上游采集停顿，未必真的能够无限增长到这个数字。

更严重的是任务等待时间：

```
300 / 50 = 6秒
```

此时摄像头中的人可能已经离开画面，但系统还在处理6秒前的数据。

对于实时监控，这种检测结果基本失去了业务价值。

---

## 2. 问题二：高频通道可能占据大部分推理资源

假设三路摄像头：

```
Channel0：60 fps

Channel1：25 fps

Channel2：15 fps
```

如果每一帧都直接压入同一个 FIFO 队列，可能得到：

```
CH0 CH0 CH1 CH0 CH2 CH0 CH1 CH0 CH0 ...
```

高频通道自然会占据更多任务位置。

在系统过载时，其他通道的检测可能长期滞后。

我们需要一种更加符合多路实时分析需求的调度方法。

---

# 十一、项目核心设计：每路保留最新任务＋通道轮转

我们的项目使用了两种主要的数据结构。

简化表示：

```
std::unordered_map<unsigned, Work> pending_;

std::deque<unsigned> ready_;
```

还有：

```
std::unordered_map<unsigned, unsigned> active_;

std::unordered_set<unsigned> paused_;
```

分别负责：

|数据结构|作用|
|---|---|
|`pending_`|保存每路最新等待执行的任务|
|`ready_`|保存等待调度的通道编号|
|`active_`|统计每个通道正在执行的任务数量|
|`paused_`|保存暂停接收新任务的通道|

理解这四个对象，就理解了我们项目推理调度器的大部分设计。

---

## 1. 为什么任务和通道编号要分别存储？

假设有四路视频。

传统队列：

```
任务队列：

CH0-F100
CH1-F200
CH0-F101
CH2-F300
CH0-F102
CH3-F400
CH1-F201
```

在这种结构中，一个通道可能积压很多帧。

我们的结构则是：

```
pending_：每路只有一个等待位置

┌─────────┬──────────────┐
│ 通道编号 │ 最新等待任务  │
├─────────┼──────────────┤
│    0    │ Frame 102    │
│    1    │ Frame 201    │
│    2    │ Frame 300    │
│    3    │ Frame 400    │
└─────────┴──────────────┘

ready_：等待调度的通道顺序

队首 → [0] [1] [2] [3] ← 队尾
```

`pending_` 决定执行哪个视频帧。

`ready_` 决定下一次处理哪个通道。

这两者分开之后，任务更新与通道公平调度就可以独立处理。

---

## 2. 模拟一次完整的任务提交流程

为了便于理解，假设工作线程此时都在忙。

### 时刻一：通道0提交第100帧

```
pending_：

0 → Frame100

ready_：

[0]
```

### 时刻二：通道1提交第200帧

```
pending_：

0 → Frame100
1 → Frame200

ready_：

[0] [1]
```

### 时刻三：通道0又提交第101帧

重点来了。

我们发现通道0已经有一个等待中的任务。

因此直接替换：

```
pending_：

0 → Frame101    ← 替换Frame100
1 → Frame200

ready_：

[0] [1]
```

原来的 Frame100 任务被丢弃。

由于它持有的图像引用使用 `shared_ptr` 管理，旧任务销毁时，相关引用也会自动释放。

同时 `ready_` 中不需要再次加入通道0。

### 时刻四：通道2提交第300帧

```
pending_：

0 → Frame101
1 → Frame200
2 → Frame300

ready_：

[0] [1] [2]
```

### 时刻五：通道0再提交第102帧

```
pending_：

0 → Frame102
1 → Frame200
2 → Frame300

ready_：

[0] [1] [2]
```

### 时刻六：一个工作线程空闲

工作线程取出：

```
ready_.front() = 0
```

然后取出：

```
pending_[0] = Frame102
```

执行之后：

```
正在执行：

Worker0 → CH0 Frame102
```

剩余：

```
pending_：

1 → Frame200
2 → Frame300

ready_：

[1] [2]
```

### 时刻七：通道0又提交第103帧

因为通道0之前的等待任务已经被取走，现在可以重新加入等待队列。

```
pending_：

0 → Frame103
1 → Frame200
2 → Frame300

ready_：

[1] [2] [0]
```

此时下一次优先处理的就是通道1。

即使通道0一直在高速提交新帧，也无法通过反复替换等待任务，抢占其他已经排队通道的位置。

这就是项目中的通道级轮转调度。

---

## 3. 项目真实的 submit() 实现

```
bool Scheduler::submit(
    unsigned id,
    Work w)
{
    std::lock_guard<std::mutex>
        lock(mutex_);

    if (stopping_ || paused_.count(id))
        return false;

    auto it = pending_.find(id);

    if (it != pending_.end()) {

        it->second = std::move(w);

        ++replaced_;

    } else {

        pending_[id] = std::move(w);

        ready_.push_back(id);
    }

    cv_.notify_one();

    return true;
}
```

逐行解释。

### 第一步：加锁

```
std::lock_guard<std::mutex> lock(mutex_);
```

因为多个视频流线程可能同时调用 `submit()`。

工作线程也可能同时访问任务队列。

所以这些共享数据结构需要互斥保护。

### 第二步：检查状态

```
if (stopping_ || paused_.count(id))
    return false;
```

如果整个调度器正在退出，或者当前通道已经暂停，就拒绝接受新的任务。

由于任务本身是 RAII 对象，拒绝提交时它所持有的引用也会随任务对象销毁而释放。

### 第三步：检查通道是否已有等待任务

```
auto it = pending_.find(id);
```

如果存在：

```
it->second = std::move(w);
```

直接使用新任务替换旧任务。

### 第四步：记录替换次数

```
++replaced_;
```

该指标会用于后续分析系统是否发生推理过载。

### 第五步：新通道加入等待队列

```
pending_[id] = std::move(w);

ready_.push_back(id);
```

只有当该通道原先没有等待任务时，才将通道编号加入调度队列。

### 第六步：唤醒工作线程

```
cv_.notify_one();
```

通知一个正在等待任务的工作线程。

---

## 4. 这种队列最大可以缓存多少任务？

假设有：

```
8路视频通道

3个推理工作线程
```

那么：

```
等待任务最多：8个

正在执行任务最多：3个
```

调度器管理的等待和执行任务合计最多为：

```
8 + 3 = 11个
```

这里不包含提交过程中暂时构建的任务以及其他模块持有的图像引用。

需要注意：

**本项目限制的是每个通道最多一个等待任务，没有强制限制每个通道只能有一个正在执行的任务。**

例如：

```
Worker0：正在检测 CH0 Frame100

Worker1：正在检测 CH0 Frame103

pending_：
CH0 → Frame106
```

这种情况在存在足够空闲工作线程、单次任务耗时较长时是可能发生的。

这也意味着同一路视频的多个推理任务可能出现完成顺序颠倒。

所以项目还必须解决结果乱序问题。

---

# 十二、工作线程如何取出并执行任务？

这里就进入你比较熟悉的 C++ 多线程知识了。

## 1. 创建工作线程

项目真实代码：

```
Scheduler::Scheduler(unsigned workers) {

    if (!workers || workers > 3)
        throw std::invalid_argument(
            "workers must be 1..3"
        );

    for (unsigned i = 0;
         i < workers;
         ++i) {

        threads_.emplace_back(
            [this, i] {
                run(i);
            }
        );
    }
}
```

当 `workers=3` 时，相当于：

```
std::thread worker0(
    [this] { run(0); }
);

std::thread worker1(
    [this] { run(1); }
);

std::thread worker2(
    [this] { run(2); }
);
```

每一个工作线程执行相同的 `run()` 函数，但有不同的编号。

编号决定它对应哪个推理引擎。

---

## 2. 没有任务时，如何等待？

不合理的方式：

```
while (running) {

    if (queue.empty())
        continue;

    process();
}
```

这种方式会发生忙等待。

即使没有任何任务，CPU 仍然不断检查队列。

另一种方式是：

```
while (running) {

    if (queue.empty()) {
        usleep(10000);
        continue;
    }

    process();
}
```

虽然降低了 CPU 占用，但如果线程刚刚睡眠时任务到达，就可能引入接近10 ms的额外等待。

因此项目使用条件变量：

```
std::condition_variable cv_;
```

配合：

```
std::unique_lock<std::mutex> lock(mutex_);

cv_.wait(lock, [this] {

    return stopping_ || !ready_.empty();

});
```

工作线程的状态发生如下变化：

```
任务队列为空
      │
      ▼
释放互斥锁并进入等待
      │
      │ 视频线程提交任务
      │ cv_.notify_one()
      ▼
重新获得互斥锁
      │
      ▼
检查等待条件
      │
      ▼
取出任务
```

这里必须使用带条件判断的 `wait()`。

因为条件变量可能出现虚假唤醒，或者线程被唤醒后，任务已经被另一个工作线程取走了。

---

## 3. 项目中的工作线程源码

```
void Scheduler::run(unsigned index) {

    for (;;) {

        Work work;
        unsigned id = 0;

        {
            std::unique_lock<std::mutex>
                lock(mutex_);

            cv_.wait(lock, [this] {
                return stopping_ ||
                       !ready_.empty();
            });

            if (stopping_)
                return;

            id = ready_.front();

            ready_.pop_front();

            work = std::move(
                pending_.at(id)
            );

            pending_.erase(id);

            ++active_[id];
        }

        try {
            work(index);
        } catch (...) {
            // 单个任务异常不退出工作线程
        }

        work = {};

        {
            std::lock_guard<std::mutex>
                lock(mutex_);

            --active_[id];
        }

        cv_.notify_all();
    }
}
```

这段代码非常重要，建议正式学习时亲自手写一次简化版本。

---

## 4. 为什么 work(index) 要放在锁外执行？

注意这一段：

```
{
    std::unique_lock<std::mutex>
        lock(mutex_);

    // 取任务

    ++active_[id];
}

// 互斥锁已经释放

work(index);
```

如果错误地这样写：

```
std::unique_lock<std::mutex> lock(mutex_);

auto work = get_work();

work(index);
```

那么工作线程在执行整个 RGA 预处理、NPU 推理和后处理期间都会占用调度器互斥锁。

假设一次推理需要30 ms：

```
Worker0：获得互斥锁
          ↓
        推理30ms
          ↓
        释放互斥锁

Worker1：等待30ms
Worker2：等待30ms

视频线程：提交任务也需要等待
```

三个工作线程实际上可能退化为串行执行。

因此项目将临界区缩小为：

```
加锁
 ↓
检查和取出任务
 ↓
记录执行状态
 ↓
解锁
 ↓
执行耗时的推理任务
 ↓
加锁
 ↓
更新完成状态
 ↓
解锁
```

这就是常见的**缩小锁粒度**。

调度器只负责保护调度器自身的数据结构。

耗时的硬件处理过程由各工作线程独立执行。

---

## 5. 为什么执行完任务后还有一句 work = {}？

```
work = {};
```

这是这段代码中非常值得关注的细节，后面面试可以主动讲。

回忆任务的定义：

```
[this, buffer, caps, t](unsigned worker) {
    ...
}
```

Lambda 内部持有：

```
shared_ptr<GstBuffer>

shared_ptr<GstCaps>
```

即使：

```
work(index);
```

已经执行完成，`work` 对象本身仍然存在。

它内部捕获的缓冲区引用也可能依然存在。

假设我们直接执行：

```
work(index);

--active_[id];

cv_.notify_all();
```

另一个正在关闭摄像头的线程看到：

```
active_[id] == 0
```

就可能认为所有推理资源已经释放，并开始销毁视频管线。

但此时工作线程中的 `work` 对象可能还没有析构。

所以项目明确要求：

```
work(index);

// 先销毁任务对象及其捕获的资源
work = {};

// 再更新正在执行的任务数量
--active_[id];

// 最后通知等待关闭的线程
cv_.notify_all();
```

整个顺序是：

```
推理完成
    ↓
释放工作任务持有的图像引用
    ↓
将active计数减一
    ↓
通知通道关闭线程
```

这里体现了一个非常重要的并发设计原则：

**任务逻辑执行完成，与任务持有的资源已经全部释放，是两个不同的时间点。**

---

# 十三、推理任务过期了怎么办？

虽然我们已经将每路等待任务限制为一个，但仍然可能出现：

- NPU 暂时繁忙。
- CPU 调度延迟。
- 推理任务等待时间过长。
- 摄像头短暂停止输入。

假设某个任务在 500 ms 前已经提交。

现在工作线程终于有时间处理它。

还有必要进行目标检测吗？

对于实时监控，这张图像可能已经失去意义。

因此项目在推理开始前再次进行超时检查。

实际代码：

```
if (now_ns() - t.ingress >
    settings.ttl_ms * 1000000ULL) {

    std::lock_guard<std::mutex> lock(mutex_);

    ++counters_[t.channel].expired_jobs;

    return;
}
```

假设：

```
ttl_ms = 200
```

由于项目内部使用纳秒时间单位：

```
200 ms = 200000000 ns
```

如果当前任务已经等待超过200 ms，直接放弃。

```
任务提交
    │
    ▼
进入等待队列
    │
    ▼
工作线程取出
    │
    ▼
任务是否超过200ms？
    │
    ├── 是 → 丢弃并统计
    │
    └── 否 → 执行推理
```

这可以避免 NPU 将计算资源浪费在过旧的视频帧上。

---

# 十四、Latest：如何处理推理结果乱序？

这是本项目中非常重要的另一个设计。

假设有三个 NPU 工作线程。

同一个通道的 Frame100 与 Frame103 分别被两个工作线程取走。

```
Worker0：Frame100
Worker1：Frame103
```

由于硬件调度、CPU 后处理或者其他因素，可能出现：

```
时间 0ms：
Worker0 开始 Frame100

时间 100ms：
Worker1 开始 Frame103

时间 130ms：
Worker1 完成 Frame103

时间 150ms：
Worker0 完成 Frame100
```

也就是：

```
较新的任务先完成
较旧的任务后完成
```

如果直接采用：

```
latest_result[channel] = result;
```

就会发生：

```
130ms：

最新检测结果 = Frame103

150ms：

最新检测结果 = Frame100
```

检测结果发生倒退。

用户可能观察到检测框突然跳回过去的位置。

因此必须保证结果缓存中的源帧顺序满足一定约束。

---

## 1. 项目中的结果发布逻辑

```
void Latest::publish(Result r) {

    std::lock_guard<std::mutex> lock(mutex_);

    auto it = latest_.find(r.tag.channel);

    if (it == latest_.end() ||

        r.tag.generation >
            it->second.tag.generation ||

        (r.tag.generation ==
             it->second.tag.generation &&

         r.tag.sequence >
             it->second.tag.sequence)) {

        latest_[r.tag.channel] =
            std::move(r);
    }
}
```

可以分成三种允许更新的情况。

### 情况一：该通道尚无检测结果

```
缓存为空

提交 Frame100

允许发布
```

### 情况二：新结果来自更新的一代视频流

```
当前缓存：
generation = 5
sequence = 1000

新检测结果：
generation = 6
sequence = 1

允许发布
```

### 情况三：同一代视频流中，新结果的帧序号更大

```
当前缓存：
generation = 5
sequence = 100

新检测结果：
generation = 5
sequence = 103

允许发布
```

如果出现：

```
当前缓存：Frame103

新完成结果：Frame100
```

则拒绝发布该旧结果。

这个过程保证了同一个缓存连续存在期间，较旧的分析结果不会覆盖已经发布的较新结果。

---

# 十五、generation：为什么帧序号还不够？

假设当前摄像头运行了很长时间。

```
Channel0

Frame10001
Frame10002
Frame10003
```

此时摄像头被拔掉了。

随后重新插入，程序重建视频管线。

新摄像头帧序号重新开始：

```
Channel0

Frame1
Frame2
Frame3
```

如果仅仅根据帧序号判断：

```
if (new.sequence > old.sequence)
    update();
```

就会认为：

```
1 < 10003

2 < 10003

3 < 10003
```

新摄像头的数据可能长时间无法覆盖旧检测结果。

还有一种更加危险的情况：

摄像头重连之后，之前尚未完成的旧任务又返回了结果。

```
新管线 Frame5 正在显示

旧管线 Frame10003 推理完成
```

如果只比较通道编号与帧序号，旧结果可能被错误地绘制到新的摄像头画面上。

所以我们增加：

```
generation
```

可以理解为视频流的生命周期代号。

```
第一次启动：

Channel0
Generation 1
Frame 1
Frame 2
Frame 3
...

发生断开
重新连接

Channel0
Generation 2
Frame 1
Frame 2
Frame 3
...
```

这样就可以使用一个三元组唯一描述视频帧的业务身份：

```
(channel, generation, sequence)
```

例如：

```
(0, 1, 10003)

(0, 2, 5)
```

虽然第二张图像的帧序号更小，但它属于更新的视频流。

---

## 1. 项目如何生成 generation？

在 `plugins.cpp` 中：

```
static std::atomic<uint64_t>
    next_generation{1};
```

当 `evinfer` 收到新的 GStreamer SEGMENT 事件时：

```
if (GST_EVENT_TYPE(e) ==
    GST_EVENT_SEGMENT) {

    s->generation = next_generation++;

    s->sequence = 0;

    s->next = 0;

    auto r = runtime();

    if (r)
        r->resume_channel(s->channel);
}
```

SEGMENT 事件用于描述一段媒体数据对应的播放区间及时间关系。

当新的媒体段开始时，项目会分配新的代号，并重置：

- 当前帧序号。
- 下一次推理计划时间。
- 当前通道已有的结果缓存。

为什么使用：

```
std::atomic<uint64_t>
```

因为多个视频管线可能在不同线程中同时接收事件。

需要保证：

```
next_generation++
```

能够安全地为不同媒体段分配不同的编号。

这里保证的是编号分配的原子性。整个通道状态的管理还需要配合事件顺序、调度器和互斥锁。

---

# 十六、evosd 如何判断一个结果是否仍然有效？

现在我们拥有了检测结果缓存：

```
latest_[channel]
```

视频线程在处理当前帧时，需要获取其中适用的结果。

但不能取出之后直接画框。

必须判断：

1. 是否存在当前通道的结果。
2. 是否属于同一代视频流。
3. 是否来自当前帧或之前的帧。
4. 检测结果是否过期。

项目实际代码：

```
std::optional<Result> Latest::get(
    const Tag& t,
    Nanoseconds at,
    Nanoseconds ttl) const
{
    std::lock_guard<std::mutex> lock(mutex_);

    auto it = latest_.find(t.channel);

    if (it == latest_.end())
        return {};

    auto& r = it->second;

    if (r.tag.generation != t.generation ||
        r.tag.sequence > t.sequence ||
        at < r.tag.ingress ||
        at - r.tag.ingress > ttl)

        return {};

    return r;
}
```

下面分别解释这几个判断。

---

## 1. 是否属于同一代视频流？

```
r.tag.generation != t.generation
```

避免使用摄像头重连之前的检测结果。

---

## 2. 是否属于未来的帧？

```
r.tag.sequence > t.sequence
```

假设当前正在处理：

```
Frame100
```

但结果缓存中已经记录了：

```
Frame103
```

由于不同线程、缓存以及处理路径可能存在时序差异，不能将未来帧的结果绘制到当前画面。

所以直接拒绝。

此时项目不会继续向前查找其他历史结果，因为缓存本身只保留最新一份结果。

---

## 3. 为什么需要判断 at < ingress？

```
at < r.tag.ingress
```

项目中的时间戳采用无符号整数。

假设出现了异常时间关系：

```
at = 100

ingress = 200
```

直接计算：

```
uint64_t age = at - ingress;
```

可能发生无符号整数回绕，得到一个很大的正数。

所以项目在相减前先检查时间关系的有效性。

---

## 4. 是否超过有效期？

```
at - r.tag.ingress > ttl
```

项目设置：

```
TTL = 200 ms
```

这里需要区分两个概念。

假设：

```
Frame100 进入检测系统：0 ms

Frame100 推理完成：150 ms

当前视频进行画框：230 ms
```

如果从推理完成时刻计算：

```
230 - 150 = 80 ms
```

看起来这个检测结果很新。

但实际上，它对应的视频画面已经是230 ms之前的。

```
230 - 0 = 230 ms
```

因此项目使用的是：

**当前时间减去检测来源帧的进入时间。**

这样才能反映检测结果实际对应的画面年龄。

---

## 5. std::optional<Result> 有什么作用？

如果结果有效：

```
return r;
```

如果结果无效：

```
return {};
```

对应使用方式：

```
std::optional<Result> result;

result = latest.get(
    tag,
    now_ns(),
    ttl
);

if (result) {
    draw_boxes(result->boxes);
}
```

这里使用 `std::optional` 避免了用空指针或者特殊错误值表示不存在的结果。

此外，项目获取的是结果副本，允许读取线程在互斥锁释放后继续安全使用这份业务数据。

---

## 6. 为什么我们的长测中仍然出现过超过200ms的检测结果？

这是我们第七轮、第八轮长测中出现的一个真实现象。

第八轮长测一共记录了288万帧编码数据。

其中3帧在编码输出时，检测结果年龄超过200 ms。

最大值：

```
207.795 ms
```

明明设置了200 ms有效期，为什么还会超过？

看下面的时间线：

```
检测来源帧进入系统
        │
        │ 0 ms
        ▼
      NPU推理
        │
        │
        ▼
       evosd
        │
        ● 检查检测结果有效期
        │ 假设此时199 ms
        │
        ▼
      RGA画框
        │
        ▼
      MPP编码
        │
        ● 编码输出统计
          假设此时207 ms
```

我们在 `evosd` 选择结果时检查200 ms门限。

后续 RGA 绘制、排队、编码等操作依然需要耗时。

所以编码输出时测得的结果年龄可能超过200 ms。

这里的时间线是对可能情况的解释。由于项目没有额外记录每次画框时的精确年龄，因此目前不能直接证明这3帧的实际超限原因。

合理的后续改进是：

- 在 `evosd` 读取结果时额外记录实际结果年龄。
- 分开统计画框时年龄与编码输出时年龄。
- 如果业务要求编码输出时必须小于200 ms，则需要为后续处理预留时间预算。

这同样是实际工程中测量指标位置非常重要的一个例子。

---

# 十七、evosd 插件如何完成整个画框流程？

前面已经介绍了 `evosd` 的职责。

现在结合前面的知识，我们就能完整理解它的处理流程。

简化后的代码：

```
static GstFlowReturn osd_transform(
    GstBaseTransform* transform,
    GstBuffer* in,
    GstBuffer* out)
{
    auto* tag = frame_meta(in);

    auto r = runtime();

    std::optional<Result> result;

    if (r && tag) {
        result = r->latest.get(
            tag->tag,
            now_ns(),
            r->settings.ttl_ms * 1000000ULL
        );
    }

    // RGA复制原图并绘制检测框
    overlay(
        input_image,
        output_dma,
        stride,
        height_stride,
        result ? result->boxes
               : std::vector<Box>{},
        roi
    );

    // 复制视频时间戳
    gst_buffer_copy_into(
        out,
        in,
        GST_BUFFER_COPY_TIMESTAMPS,
        0,
        -1
    );

    // 添加业务元数据
    if (tag) {
        auto* meta =
            add_frame_meta(out, tag->tag);

        if (result)
            meta->result = new Result(*result);
    }

    return GST_FLOW_OK;
}
```

结合上一节 RGA 的内容，可以得到完整的数据流：

```
输入视频帧
     │
     ▼
读取当前帧 GstMeta
     │
     ▼
获取当前通道最新检测结果
     │
     ▼
检查 generation、sequence、TTL
     │
     ├── 有效 → 获取检测框
     │
     └── 无效 → 空检测框列表
     │
     ▼
从缓冲池获取独立输出缓冲区
     │
     ▼
RGA复制或转换视频图像
     │
     ▼
绘制 ROI 与有效检测框
     │
     ▼
复制 PTS 等时间信息
     │
     ▼
添加输出 GstMeta
     │
     ▼
发送到 tee
```

图中将缓冲区准备画在数据处理附近便于理解。实际 GStreamer 会在调用 `transform()` 前，通过 `prepare_output_buffer` 等流程准备输出缓冲区。

### 这里最重要的特点

无论当前是否已经获得 AI 检测结果，视频处理模块都可以继续处理画面。

```
有检测结果 → 显示画框后的画面

无检测结果 → 显示没有检测框的画面
```

这就是实现检测与视频解耦的关键。

---

# 十八、摄像头断开时，如何安全停止异步任务？

这是项目中另一个非常值得深挖的部分。

假设通道0的摄像头被拔掉了。

程序需要执行：

```
gst_element_set_state(
    pipeline,
    GST_STATE_NULL
);

gst_object_unref(pipeline);
```

但是此时的系统状态可能为：

```
Channel0：

Worker0 正在检测 Frame100

Worker1 正在检测 Frame103

等待队列中还有 Frame106
```

如果直接开始销毁管线，就可能与推理线程持有的缓冲区发生生命周期冲突。

因为摄像头采集器、解码器以及它们的缓冲池可能正在等待下游归还数据。

项目采用了分阶段的资源释放流程。

---

## 1. 第一步：暂停当前通道

```
scheduler_->pause(id);
```

先禁止该通道继续提交新的推理任务。

```
paused_.insert(id);
```

此时其他通道仍然可以继续提交任务。

---

## 2. 第二步：取消尚未执行的任务

```
pending_.erase(id);
```

删除当前通道的等待任务。

因为任务使用了 `shared_ptr` 管理视频引用，所以删除任务时也会自动释放所持有的缓冲区。

同时从等待通道队列删除相应编号：

```
ready_.erase(
    std::remove(
        ready_.begin(),
        ready_.end(),
        id
    ),
    ready_.end()
);
```

---

## 3. 第三步：等待已运行的任务完成

```
cv_.wait(lock, [this, id] {
    return active_[id] == 0;
});
```

此时：

```
新任务：拒绝提交

等待任务：已经清空

执行任务：等待正常结束
```

当该通道所有正在执行的推理任务都释放了其图像引用：

```
--active_[id];

cv_.notify_all();
```

等待中的通道关闭线程就可以继续执行。

项目完整代码：

```
void Scheduler::pause(unsigned id) {

    std::unique_lock<std::mutex>
        lock(mutex_);

    paused_.insert(id);

    pending_.erase(id);

    ready_.erase(
        std::remove(
            ready_.begin(),
            ready_.end(),
            id
        ),
        ready_.end()
    );

    cv_.wait(lock, [this, id] {
        return active_[id] == 0;
    });
}
```

注意：

```
cv_.wait(...)
```

等待过程中会释放互斥锁，因此工作线程能够获得锁，更新 `active_`。

如果在持有互斥锁的情况下使用普通循环等待：

```
while (active_[id] != 0) {
    // 一直等待
}
```

而工作线程又要获得同一个锁才能更新计数，就会形成死锁。

---

## 4. 第四步：清空旧检测结果

```
latest.reset(id);
```

将这个通道原有的检测结果从缓存中删除。

```
void Latest::reset(unsigned id) {
    std::lock_guard<std::mutex>
        lock(mutex_);

    latest_.erase(id);
}
```

---

## 5. 第五步：关闭 GStreamer 管线

项目 `main.cpp` 中的主要逻辑：

```
void stop_channel(Channel& c) {

    auto r = ev::runtime();

    if (r)
        r->pause_channel(c.id);

    if (c.pipe) {
        gst_element_set_state(
            c.pipe,
            GST_STATE_NULL
        );

        gst_object_unref(c.pipe);

        c.pipe = nullptr;
    }
}
```

最终关闭顺序：

```
摄像头断开 / 管线异常
            │
            ▼
       禁止提交新任务
            │
            ▼
       删除等待中的任务
            │
            ▼
       等待正在执行的任务
            │
            ▼
       释放任务持有的引用
            │
            ▼
       清理旧检测结果
            │
            ▼
       管线切换至 NULL
            │
            ▼
       释放管线对象
            │
            ▼
        等待重连
```

这套机制降低了异步任务与管线销毁之间的资源竞争。

但它仍有一个局限性：

如果某个已经提交的硬件任务永久不返回，那么 `active_[id]` 无法清零，暂停操作仍可能一直等待。

这也是为什么工程上还需要外部监测、超时诊断以及驱动故障恢复机制。

我们不能因为加入了互斥锁和条件变量，就认为整个系统能够避免所有死锁。

---

# 十九、程序整体退出时，如何关闭线程池？

摄像头断开时，只需要暂停其中一个通道。

但当整个程序退出时，需要停止全部工作线程。

项目中：

```
void Scheduler::stop() {

    {
        std::lock_guard<std::mutex>
            lock(mutex_);

        if (stopping_)
            return;

        stopping_ = true;

        pending_.clear();

        ready_.clear();
    }

    cv_.notify_all();

    for (auto& t : threads_) {
        if (t.joinable())
            t.join();
    }
}
```

我们来分析几个关键点。

## 1. 为什么要设置 stopping_？

通知整个调度器不再接收新任务。

```
stopping_ = true;
```

之后执行：

```
submit(...)
```

会直接返回失败。

---

## 2. 为什么清空 pending_？

程序已经准备退出，新的视频分析结果没有继续生成的必要。

直接销毁等待任务，并释放任务持有的图像引用。

已经开始执行的任务则等待它们正常结束。

---

## 3. 为什么要 notify_all()？

假设三个工作线程中：

```
Worker0：正在推理

Worker1：等待任务

Worker2：等待任务
```

如果仅仅执行：

```
stopping_ = true;
```

Worker1 和 Worker2 可能仍然在条件变量上等待。

后续执行 `join()` 时，就会等待这些线程退出。

所以需要：

```
cv_.notify_all();
```

唤醒所有等待中的线程。

然后它们检查：

```
if (stopping_)
    return;
```

主动退出。

---

## 4. 为什么 join() 必须放在锁外？

假设错误地写成：

```
std::lock_guard<std::mutex> lock(mutex_);

stopping_ = true;

cv_.notify_all();

for (auto& t : threads_) {
    t.join();
}
```

可能出现：

```
主线程：
持有mutex
等待工作线程退出

工作线程：
等待获得mutex
才能检查stopping_并退出
```

形成典型的循环等待。

所以必须先结束锁的作用域：

```
{
    std::lock_guard<std::mutex> lock(mutex_);

    stopping_ = true;
}

// 此处互斥锁已经释放

cv_.notify_all();

for (auto& t : threads_)
    t.join();
```

这个问题是 C++ 多线程面试中非常常见的考点。

而我们的项目具有实际的使用场景，可以结合具体代码解释。

---

# 二十、项目中的性能数据如何体现调度器的价值？

前面讲了很多设计，现在需要回到实际测试数据。

我们曾经进行过多路高负载实验。

实际结果来自[性能对照报告](D:/EDA/1-Linux Projects/rk3588-edgevision/docs/experiments/performance.md)和[三摄与八路负载报告](D:/EDA/1-Linux Projects/rk3588-edgevision/docs/experiments/tri-20261213.md)。

## 1. 正常负载下

第八轮8小时测试：

|指标|结果|
|---|--:|
|输入视频|四路1080p25|
|目标检测频率|每路11次/秒|
|实际检测频率|每路11次/秒|
|总编码帧数|288万|
|总推理次数|1267200|
|等待任务替换|0|
|过期任务|0|
|推理错误|0|

说明在当前固定素材与负载条件下，工作池可以稳定处理所有按目标频率提交的任务。

注意，视频本身有：

```
4 × 25 = 100 帧/秒
```

而 AI 检测为：

```
4 × 11 = 44 次/秒
```

两者本来就不相等。

其中剩余约56帧/秒没有提交新的推理任务，它们仍然可以正常显示和编码。

这是主动限频的结果，不能算作推理任务丢失。

---

## 2. 过载情况下

项目曾使用八路固定 H.264 视频，每路请求25次/秒检测。

意味着：

```
8 × 25 = 200 次推理/秒
```

当时部分对照实验中，实际完成的总检测频率约为95.7次/秒。

另一次60秒高负载实验中，实际完成约82.55次/秒，并记录了6993次待处理任务替换。

虽然不同实验的配置与条件存在差别，但共同现象是：

```
检测需求超过处理能力
         │
         ▼
新任务替换等待中的旧任务
         │
         ▼
不形成无限长度的推理队列
         │
         ▼
视频仍保持接近25 fps输出
```

这就是有界任务队列的价值。

系统过载时，优先降低实际 AI 分析频率，尽可能维持实时视频的连续性。

---

## 3. 如何区分不同类型的丢帧？

这是一个非常值得面试时主动提及的知识点。

|类型|原因|是否代表系统异常|
|---|---|---|
|主动抽帧|视频25 fps，设置检测11次/秒|否，设计行为|
|等待任务替换|NPU工作池来不及处理旧任务|反映推理压力|
|过期任务丢弃|任务等待时间超过TTL|反映时序或性能问题|
|视频队列丢帧|下游消费速度不足|需要进一步分析|
|缓冲池耗尽丢帧|下游持有资源过久|需要重点检查|
|USB传输坏帧|数据包错误或图像不完整|采集路径异常|
|推理错误|RKNN调用或模型处理失败|需要排查|

所以当别人问：

> 你的项目有没有丢帧？

不能笼统回答没有。

应该明确回答在哪一层、什么条件下、基于哪些指标进行判断。

例如：

> 四路8小时固定视频回放实验中，编码输出的288万条视频记录时间戳连续，推理工作池没有记录等待任务替换、过期和推理错误。AI 每秒11次检测属于主动限频。在进一步提高输入和检测负载时，系统会主动替换等待中的旧推理任务，避免延迟失控。

这比简单回答“零丢帧”更具有可信度。

---

# 二十一、这些并发机制是如何进行单元测试的？

项目中有一个容易被忽略的亮点：我们并没有将所有逻辑都绑定在 RK3588 开发板上。

例如：

- Letterbox 几何计算。
- 检测框坐标还原。
- IoU 和 NMS。
- 多线程调度器。
- 最新结果缓存。
- 推理任务替换。
- 通道暂停与资源释放。

这些核心逻辑可以在 PC 上独立测试。

项目测试源码：

[tests/core_tests.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/tests/core_tests.cpp)

我刚刚重新执行了主机核心测试，测试通过。

这里重点讲三个例子。

## 1. 如何测试被替换任务是否释放资源？

可以使用：

```
std::shared_ptr
std::weak_ptr
```

简化示意：

```
auto frame = std::make_shared<Frame>();

std::weak_ptr<Frame> weak = frame;

scheduler.submit(
    1,
    [frame](unsigned) {
        // 使用frame
    }
);

frame.reset();
```

此时假设工作线程已经被其他任务占用，这个任务处于等待状态。

```
weak.expired() == false
```

因为等待任务仍然持有图像引用。

接下来提交同一通道的新任务：

```
scheduler.submit(
    1,
    [](unsigned) {
        // 新任务
    }
);
```

旧任务被替换。

如果没有其他引用：

```
weak.expired() == true
```

就说明旧任务持有的资源已经正确释放。

这比只观察内存占用是否上升更能直接验证特定的资源生命周期行为。

---

## 2. 如何测试旧结果不会覆盖新结果？

先发布：

```
result.sequence = 100;

latest.publish(result);
```

再发布更旧的结果：

```
result.sequence = 95;

latest.publish(result);
```

此时进行读取：

```
auto r = latest.get(...);
```

应当依然获得：

```
Frame100
```

同样还可以验证：

- 旧 generation 的结果被拒绝。
- 超过 TTL 的结果被拒绝。
- 超前于当前帧的结果被拒绝。
- reset 后不存在旧结果。

---

## 3. 如何测试通道关闭是否等待正在运行的任务？

测试可以使用：

```
std::promise
std::future
```

人为构造一个尚未完成的推理任务：

```
scheduler.submit(3, [&](unsigned) {

    entered.set_value();

    release_future.wait();
});
```

然后在另外一个线程调用：

```
scheduler.pause(3);
```

此时工作线程还在等待释放信号。

预期：

```
pause(3) 不能提前返回
```

随后：

```
release.set_value();
```

让任务完成。

预期：

```
任务退出
   ↓
图像资源释放
   ↓
active计数清零
   ↓
pause(3) 返回
```

最后验证暂停后的通道无法继续提交任务。

这种测试方式比依赖真实 NPU 偶发变慢来复现竞态更加可控。

---

# 二十二、完整的软件架构复盘

到这一节，我们已经能够理解整个 EdgeVision 项目最核心的软件结构。

```
                     C++ 主控制程序
             配置 / 管线 / 重连 / 状态管理
                          │
     ┌────────────────────┼────────────────────┐
     ▼                    ▼                    ▼
  Channel0             Channel1             Channel2
     │                    │                    │
  视频采集              视频采集               视频采集
     │                    │                    │
  必要解码              必要解码               必要解码
     │                    │                    │
  evinfer              evinfer               evinfer
     │  │                 │  │                  │  │
     │  └─────────────────┼──┼──────────────────┼──┘
     │                    │  │                  │
     │                    │  ▼                  │
     │                    │ Runtime             │
     │                    │  │                  │
     │                    │  ▼                  │
     │                    │ Scheduler           │
     │                    │  │                  │
     │            ┌───────┼──┴───────┐          │
     │            ▼       ▼          ▼          │
     │         Worker0  Worker1   Worker2       │
     │            │       │          │          │
     │          RGA      RGA        RGA         │
     │            │       │          │          │
     │          NPU0     NPU1       NPU2        │
     │            │       │          │          │
     │            └───────┼──────────┘          │
     │                    ▼                     │
     │               Latest结果缓存             │
     │                    │                     │
     ▼                    ▼                     ▼
   evosd                evosd                 evosd
     │                    │                     │
 RGA绘制               RGA绘制                RGA绘制
     │                    │                     │
    tee                  tee                   tee
     │                    │                     │
     ├──→ 编码推流         ├──→ 编码推流          ├──→ 编码推流
     │                    │                     │
     └────────────────────┼─────────────────────┘
                          ▼
                     GPU视频墙
```

图中省略了各通道之间的部分连接。每一路视频都有独立的 `evinfer → evosd` 视频路径，所有通道共享推理资源和按通道索引的结果缓存。

总结起来，整个系统中最有价值的设计有五个：

1. **模块化**：通过自定义 GStreamer 元素封装 AI 检测和结果叠加。
2. **异步化**：推理线程与视频线程独立执行。
3. **资源共享**：多个视频通道共享三个 RKNN 推理上下文。
4. **有界调度**：每路只有一个等待任务，使用最新帧替换策略。
5. **生命周期管理**：通过 RAII、帧标识与安全停机机制管理共享资源。

---

# 二十三、本节面试高频问题

## 1. 你们为什么要自定义 GStreamer 插件？

> GStreamer 已经提供了视频采集、编解码、显示和推流等基础元素，但我们的业务还需要 AI 目标检测、结果叠加和硬件内存适配。为此项目基于 GstBaseTransform 实现了 evinfer、evosd 和 evdmabridge 三个元素，使业务功能能够直接集成到标准视频处理管线中，复用 GStreamer 的格式协商、缓冲区和状态管理机制。

## 2. transform_ip 和 transform 有什么区别？

> transform_ip 用于原地处理输入缓冲区，适合添加元数据、统计以及异步任务提交。transform 接收独立的输入和输出缓冲区，适合图像变换等操作。项目中的 evinfer 使用 transform_ip，evosd 通过 transform 在独立的 DMA 输出缓冲区中完成画框。

## 3. 为什么 AI 推理没有阻塞视频显示？

> 项目将推理任务与视频处理路径解耦。evinfer 对视频帧进行时间限频并将任务提交给共享工作池，提交后原视频继续向下游流动。evosd 从结果缓存中获取最近有效的检测结果并进行画框，因此检测频率可以低于视频帧率。

## 4. 为什么只增加一个 GStreamer queue 还不够？

> queue 可以建立线程边界，但如果 AI 检测仍然是显示路径中的同步处理阶段，那么下游视频吞吐依然会受到推理速度限制。我们将推理任务独立提交，视频线程无需等待当前帧的检测结果，从业务逻辑层面将两种处理速率解耦。

## 5. 异步推理时如何保证视频帧内存有效？

> 在提交异步任务之前调用 gst_buffer_ref 和 gst_caps_ref 增加引用，并通过带自定义删除器的 shared_ptr 管理这些引用。Lambda 按值捕获对应的资源，因此任务执行完成、异常退出或者被新任务替换时，都能自动释放引用。

## 6. 如果视频帧产生速度快于推理速度怎么办？

> 使用有界的最新帧任务队列，每个通道最多保留一个尚未执行的任务。新任务到达时直接替换等待中的旧任务，并释放原有资源。工作线程在执行前还会检查任务年龄，避免继续计算已经失去实时价值的数据。

## 7. 如何防止某一路摄像头占用全部推理资源？

> 调度器分别维护通道对应的最新任务映射和等待通道队列。一个通道已经在等待时，新的任务只更新对应的任务内容，不重复加入队列。工作线程按照通道进入等待队列的顺序进行调度，从而减少高频通道对其他通道的挤占。

## 8. 为什么不能使用普通的 FIFO 队列？

> 普通 FIFO 会保留所有历史推理任务。当处理能力不足时，队列不断积压，既增加视频缓冲区持有量，又会导致检测结果越来越落后于实际画面。实时监控更加关注最新画面，因此采用每路等待任务覆盖机制。

## 9. 如何解决多线程推理结果乱序的问题？

> 每个检测任务携带通道编号、视频流代号和帧序号。推理完成后，结果缓存只接受更新一代或者同一代中帧序号更大的结果，防止较早提交但较晚完成的任务覆盖更新的检测结果。

## 10. 为什么摄像头重连之后还要使用 generation？

> 重连后帧序号和媒体时间戳可能重新开始，而且旧管线的任务可能仍在结束过程中。generation 用于区分不同视频流生命周期，只有与当前视频流代号一致的检测结果才能参与绘制，从而避免跨生命周期的数据污染。

## 11. 工作线程如何实现同步？

> 通过互斥锁保护共享调度数据结构，使用条件变量让空闲线程等待任务。工作线程获得任务后立即释放调度锁，在锁外完成 RGA 和 NPU 等耗时操作，结束后再加锁更新活动任务计数，并通知等待资源释放的线程。

## 12. 如何实现摄像头断开时的安全销毁？

> 首先暂停该通道的新任务提交，清除等待中的推理任务，然后通过条件变量等待已执行任务完成并释放视频帧引用。最后清空检测结果缓存，再将 GStreamer 管线切换到 NULL 状态并释放相关资源。

## 13. 异步推理有什么代价？

> 由于画面不等待当前帧的推理结果，显示的检测框可能来自之前的视频帧，快速运动场景容易出现检测框滞后。项目通过限制推理任务队列、提高实际推理吞吐、检查结果来源帧时间以及设置200 ms有效期来控制这种影响。

---

# 二十四、本节学习优先级

考虑到你只有三天时间，本节建议优先掌握具体的软件设计，GObject 宏和插件注册细节可以降低优先级。

|知识点|优先级|掌握要求|
|---|---|---|
|视频与AI推理解耦|★★★★★|能独立画出架构图|
|最新帧任务替换|★★★★★|能手写简化版 submit|
|共享线程池与条件变量|★★★★★|能手写简化版 worker|
|shared_ptr 自定义删除器|★★★★★|能解释双层引用计数|
|通道公平调度|★★★★★|能模拟多个通道的调度过程|
|帧序号与 generation|★★★★★|能解释乱序与重连|
|安全停机与资源释放|★★★★★|能分析死锁和释放顺序|
|GstBaseTransform|★★★★★|能解释两种处理回调|
|GstMeta|★★★★☆|能解释元数据复制及释放|
|检测频率控制|★★★★☆|能解释累计时间漂移|
|推理结果有效期|★★★★☆|能区分结果年龄和处理耗时|
|单元测试设计|★★★★☆|理解如何构造并发测试|
|GObject 类型注册宏|★★☆☆☆|知道用途即可|

---

# 二十五、这一节如何转化为你的面试竞争力？

如果面试官问你：

> 你的项目中最有技术难度的软件模块是什么？

除了双 USB 带宽冲突和之前的长测故障，我更建议你优先讲解这一节的异步推理调度器。

因为它能够同时体现：

- C++ 语言能力。
- STL 容器使用。
- 智能指针与资源管理。
- Lambda 表达式。
- 线程池设计。
- 互斥锁与条件变量。
- 并发数据一致性。
- GStreamer 插件开发。
- 实时系统的任务调度策略。
- 嵌入式硬件资源限制。

你可以将其组织成下面这段完整回答：

> 项目中比较核心的一个模块是多路视频共享的异步推理调度器。
> 
> 由于视频输出需要维持25 fps，而AI检测不需要处理每一帧，如果直接在视频线程中同步执行推理，就会造成视频阻塞。因此项目将分析与画框拆分为两个自定义GStreamer元素。
> 
> 分析元素按照时间间隔提交推理任务，后台建立三个独立的RKNN推理上下文，分别绑定三个NPU核心。调度器为每个视频通道保留一个最新等待任务，通过通道队列进行轮转调度，避免高频通道占用过多资源，同时防止历史任务积压。
> 
> 在资源管理方面，通过GStreamer引用计数和带自定义删除器的shared_ptr保证异步任务期间的视频帧有效。检测结果通过通道编号、视频流代号和帧序号进行管理，防止结果乱序和摄像头重连后的旧数据污染。
> 
> 最终在四路1080p25固定视频回放场景下，系统能够维持每路11次每秒的目标检测，并完成8小时持续运行验证。

这段内容建议作为后面正式模拟面试时重点掌握的项目讲解之一。

---

**下一节是第二天的最后一课，也是整个项目最具 Rockchip 硬件平台特色的一课。**

# 第八课：DMA-BUF、零拷贝、EGL/OpenGL ES 与双屏显示

届时将重点解决：

- DMA、DMA-BUF、CMA、IOMMU 分别是什么。
- 虚拟地址、物理地址、IOVA 和文件描述符之间的关系。
- 为什么不同硬件能够共享同一块内存。
- CPU Cache 一致性问题为什么会导致画面异常。
- `mmap()` 和零拷贝是什么关系。
- 为什么 MPP 和 GPU 都支持 NV12，却仍然发生协商失败。
- 我们自定义的 `evdmabridge` 元素究竟解决了什么问题。
- EGL、OpenGL ES、Mali GPU、Wayland 和 Weston 的区别。
- GPU 如何将多路视频合成为一个视频墙。
- MIPI 触摸屏与 HDMI 大屏如何实现异显和交互控制。
- 项目中系统 CPU 平均占用从 46.2% 降至 33.7% 的优化究竟是如何实现和验证的。

如果说第七课体现的是你的 **C++ 软件工程能力**，那么第八课体现的就是你的 **Linux 嵌入式底层与异构硬件协同能力**。