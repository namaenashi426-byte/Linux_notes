# 第二课：GStreamer 视频处理框架

**预计学习时间：25 分钟**

对应简历第一条：

> 基于 GStreamer 搭建多路视频处理管线，接入 USB、CSI 摄像头及网络视频流，利用 MPP 实现硬件编解码，通过 RTSP 实现视频推流。

这一节先解决 GStreamer 的问题，MPP、V4L2 和 RTSP 后面单独讲解。

---

## 一、为什么需要 GStreamer？

假设让你用 C++ 实现一个简单的视频监控程序，采集摄像头画面并显示出来。

按照传统的 Linux 编程思路，你可能会这样写：

```
while (running) {
    Frame frame = camera.capture();    // 采集
    Frame raw = decoder.decode(frame); // 解码
    Frame rgb = convert(raw);          // 格式转换
    display.show(rgb);                 // 显示
}
```

如果加入 AI 检测和网络推流呢？

```
while (running) {
    Frame frame = camera.capture();
    Frame raw = decoder.decode(frame);

    Frame input = resize(raw);
    Result result = detect(input);

    draw_boxes(raw, result);
    display.show(raw);

    Frame encoded = encoder.encode(raw);
    network.send(encoded);
}
```

功能上似乎没有问题，但存在几个明显的缺陷：

- **串行阻塞**：AI 推理慢了，整个视频画面就会卡顿。
- **模块耦合**：更换摄像头或者编码方式，需要修改程序逻辑。
- **内存管理复杂**：不同硬件对图像格式、内存布局有不同要求。
- **多线程管理复杂**：需要自己处理线程通信、缓冲队列、同步和资源释放。
- **时间同步复杂**：需要控制视频播放速度和处理时间戳。

这些问题几乎是所有多媒体程序都需要解决的。

因此我们引入了 GStreamer。

**GStreamer 是一个基于插件和数据流架构的开源多媒体处理框架。** 它提供了一套标准机制，让不同功能的模块能够连接、传递数据并协同工作。

你可以把它理解为一套专门用于构建音视频处理流水线的软件框架。

---

## 二、先看一个最简单的 GStreamer 示例

Linux 下可以直接执行：

```
gst-launch-1.0 videotestsrc ! videoconvert ! autovideosink
```

执行后会出现一个测试视频窗口。

这条命令对应的处理过程为：

```
┌──────────────┐    ┌──────────────┐    ┌───────────────┐
│ videotestsrc │───→│ videoconvert │───→│ autovideosink │
│ 生成测试画面  │    │ 图像格式转换  │    │   显示画面     │
└──────────────┘    └──────────────┘    └───────────────┘
```

其中的 `!` 表示连接前后两个模块。

如果换成 USB 摄像头：

```
gst-launch-1.0 v4l2src device=/dev/video0 \
    ! videoconvert \
    ! autovideosink
```

如果摄像头输出的是 MJPEG 压缩数据，就需要加入解码器：

```
gst-launch-1.0 v4l2src device=/dev/video0 \
    ! image/jpeg \
    ! jpegdec \
    ! videoconvert \
    ! autovideosink
```

这里先理解语法即可，实际设备节点和支持格式需要根据板端环境确定。

你会发现，通过替换或者添加模块，就能改变整个视频处理流程。

这也是我们项目可以同时支持 USB、CSI、文件、RTSP 等不同输入源的基础。

---

## 三、GStreamer 的八个核心概念

这是本节最重要的内容，也是面试官容易追问的地方。

|概念|含义|可以类比为|
|---|---|---|
|Pipeline|管线|完整的视频处理系统|
|Element|元素|具有独立功能的处理模块|
|Plugin|插件|提供一种或多种元素的软件库|
|Pad|连接端口|模块的数据输入输出接口|
|Caps|能力描述|数据格式及兼容性约定|
|GstBuffer|数据缓冲区|携带视频数据的对象|
|Bus|消息总线|管线向应用程序报告状态的通道|
|Queue|队列|数据缓冲与线程分离模块|

我们逐个讲解。

### 1. Pipeline：管线

Pipeline 是 GStreamer 的顶层容器，负责管理其中的元素、整体状态和时钟。

例如：

```
Pipeline
┌─────────────────────────────────────────────────┐
│                                                 │
│  v4l2src ──→ jpegdec ──→ videoconvert ──→ sink  │
│                                                 │
└─────────────────────────────────────────────────┘
```

对应 C++ 创建方式：

```
GstElement* pipeline = gst_pipeline_new("camera-pipeline");
```

我们的项目为每路输入建立独立的视频处理管线，另外设置 GPU 合成管线。

```
Pipeline 0：USB摄像头① → 检测 → 画框 → 编码推流
Pipeline 1：CSI摄像头  → 检测 → 画框 → 编码推流
Pipeline 2：USB摄像头② → 检测 → 画框 → 编码推流

GPU Pipeline：接收各路预览画面 → 合成 → 显示
```

**为什么要建立独立管线？**

因为某一路摄像头可能突然被拔掉，某一路网络流可能突然断开。

独立管线允许程序单独销毁、重建故障通道，减少对其他通道的影响。

当然，它们仍然共享 NPU、GPU 和部分驱动资源，所以独立管线不能保证完全故障隔离。

---

### 2. Element：元素

Element 是实际执行数据处理工作的功能模块。

GStreamer 中的元素大致分为三类：

|类型|作用|示例|
|---|---|---|
|Source|产生数据|`v4l2src`、`filesrc`、`rtspsrc`|
|Filter|处理数据|`videoconvert`、`jpegdec`、`mppvideodec`|
|Sink|消费数据|`glimagesink`、`filesink`、`appsink`|

例如创建一个摄像头采集元素：

```
GstElement* source =
    gst_element_factory_make("v4l2src", "camera");
```

设置它的属性：

```
g_object_set(source,
             "device", "/dev/video0",
             nullptr);
```

这里的 `g_object_set()` 来源于 GLib 的 GObject 对象系统。

你可以把它理解为通过统一接口设置模块的成员属性。

---

### 3. Plugin：插件

Element 和 Plugin 很容易混淆。

例如：

```
libgstrockchipmpp.so
│
├── mppvideodec    硬件视频解码
├── mppjpegdec     硬件JPEG解码
└── mpph264enc     硬件H.264编码
```

这里的 `.so` 动态库是插件，其中注册的各个功能模块是元素。

我们的项目也有自己的插件：

```
libgstedgevision.so
│
├── evinfer        异步目标检测
├── evosd          检测结果叠加
└── evdmabridge    DMA-BUF格式适配
```

这就是简历中**自定义 GStreamer 插件**的实际含义。

举一个具体例子，普通的视频处理管线：

```
摄像头 → 解码器 → 显示
```

加入我们自己的元素以后：

```
摄像头 → 解码器 → evinfer → evosd → 显示
```

通过统一的 GStreamer 接口，就能将自己的 AI 算法接入多媒体处理流程。

插件开发是这个项目非常值得深入掌握的部分，第二天会重点展开。

---

### 4. Pad：元素之间如何连接？

每个元素都需要数据输入输出接口，这个接口叫 Pad。

Pad 分为两种基本方向：

- `src pad`：输出数据。
- `sink pad`：接收数据。

```
   摄像头                 解码器                  显示器

┌──────────┐       ┌────────────────┐       ┌───────────┐
│          │       │                │       │           │
│ v4l2src  │       │    jpegdec     │       │ videosink │
│          │       │                │       │           │
│    [src]─┼──────→┼─[sink]  [src]──┼──────→┼─[sink]    │
└──────────┘       └────────────────┘       └───────────┘
```

在 C++ 中可以使用：

```
gst_element_link(source, decoder);
gst_element_link(decoder, sink);
```

底层会尝试寻找兼容的 Pad 并建立连接。

Pad 还有三种常见的创建方式：

|类型|特点|示例|
|---|---|---|
|Always|元素创建时就存在|`videoconvert`|
|Sometimes|根据实际数据动态创建|`qtdemux`、`rtspsrc`|
|Request|使用时主动申请|`tee`、部分混合器|

例如一个 MP4 文件可能包含视频、音频和字幕。只有解析文件后，`qtdemux` 才知道需要创建多少个输出 Pad。

所以有时需要监听：

```
g_signal_connect(demux,
                 "pad-added",
                 G_CALLBACK(on_pad_added),
                 nullptr);
```

这就是所谓的**动态 Pad 连接**。

---

### 5. Caps：两个元素能连接就一定能工作吗？

不一定，还需要保证数据格式兼容。

例如摄像头输出：

```
MJPEG
1920 × 1080
30 fps
```

而显示模块只接受：

```
RGB
1920 × 1080
30 fps
```

直接连接显然无法正常工作。

GStreamer 使用 Caps（Capabilities）描述元素能够提供或者接受的数据格式。

例如：

```
video/x-raw,
format=NV12,
width=1920,
height=1080,
framerate=25/1
```

对应含义：

|字段|含义|
|---|---|
|`video/x-raw`|未压缩视频|
|`NV12`|像素存储格式|
|`width`|宽度|
|`height`|高度|
|`framerate`|帧率|

在管线中可以主动限制格式：

```
gst-launch-1.0 v4l2src device=/dev/video0 \
    ! video/x-raw,format=NV12,width=1920,height=1080 \
    ! autovideosink
```

这里需要特别注意：

**Caps 负责描述和限制格式，本身不会转换图像格式。**

假如设备不支持 NV12，仅仅写上这段 Caps 并不能让它输出 NV12，仍需要加入格式转换模块。

#### 什么是格式协商？

假设：

```
元素A支持输出：NV12、RGB、I420
元素B支持输入：NV12、BGR
```

双方可以选择共同支持的 NV12。

如果没有兼容格式，可能出现：

```
streaming stopped, reason not-negotiated
```

这就是 GStreamer 中非常常见的协商失败问题。

#### 我们的项目中就实际遇到过

MPP 解码器输出的数据和 GPU 接收的数据，虽然都是 NV12 图像，但双方对于 DMA-BUF 内存及其布局的描述存在差异。

```
MPP 解码器
    │
    │ NV12 + 旧式内存描述
    ▼
   ×   协商失败
    │
    ▼
GPU glupload
```

最终项目加入了自定义适配元素：

```
MPP 解码器
    │
    ▼
evdmabridge
    │
    │ 补充并适配DMA-BUF格式描述
    ▼
GPU glupload
```

这个元素保留符合要求的底层图像内存，调整双方理解的数据描述方式，避免额外的 CPU 图像复制。

这也是我们后续 GPU 性能优化的基础。

---

### 6. GstBuffer：视频数据是如何流动的？

假设你自己设计一个视频帧结构体，可能会这样写：

```
struct VideoFrame {
    unsigned char* data;

    int width;
    int height;

    uint64_t timestamp;
    int ref_count;
};
```

GStreamer 已经提供了类似的标准对象，叫作 `GstBuffer`。

它可以携带实际数据对应的内存对象、时间戳和附加元数据。

```
GstBuffer
┌──────────────────────────────┐
│ PTS       显示时间戳          │
│ DTS       解码时间戳          │
│ Duration  持续时间            │
│ Flags     状态标志            │
├──────────────────────────────┤
│ GstMemory                    │────→ 实际图像内存
├──────────────────────────────┤
│ GstMeta                      │────→ 附加信息
└──────────────────────────────┘
```

宽高和像素格式通常由协商后的 Caps、`GstVideoInfo` 以及相关视频元数据描述。

#### 为什么 GstBuffer 非常重要？

因为同一帧图像可能需要同时被多个模块使用。

```
                GstBuffer
                    │
         ┌──────────┴──────────┐
         ▼                     ▼
     GPU显示模块            编码模块
```

如果每次传递都复制完整图像，就会产生很大的内存带宽消耗。

GStreamer 提供引用计数机制：

```
// 增加引用
GstBuffer* saved = gst_buffer_ref(buffer);

// 使用图像数据
process(saved);

// 释放引用
gst_buffer_unref(saved);
```

增加引用通常只需要修改引用计数，不需要复制图像像素。

当最后一个引用释放后，缓冲区可以被销毁或归还缓冲池。

#### GstMeta 在我们的项目中有什么用？

视频帧除了图像本身，还需要携带额外的业务信息。

例如：

```
struct FrameTag {
    int channel_id;       // 通道编号
    uint64_t generation;  // 管线代号
    uint64_t sequence;    // 帧序号
    uint64_t ingress;     // 帧进入系统的时间
};
```

通过 GstMeta，可以让这些信息伴随视频帧在管线中流动。

我们的项目利用这种机制传递帧标识、时序信息和检测结果引用。

例如：

```
第100帧
├── 图像数据
├── 通道编号：2
├── 帧序号：100
├── 进入时间
└── 最近有效的AI检测结果
```

后面的绘制模块就能够知道这张画面属于哪个通道、应该绘制哪些检测框。

---

### 7. Bus：应用程序如何知道管线出问题了？

GStreamer 的视频数据主要沿着 Pad 流动，但应用程序还需要知道：

- 摄像头是否断开？
- 视频文件是否播放结束？
- 解码器是否发生错误？
- 管线状态是否切换成功？

这些信息主要通过消息总线 `GstBus` 传递。

```
          C++ 主控制程序
                 ▲
                 │ 消息
              GstBus
                 ▲
                 │
 摄像头 ──→ 解码器 ──→ 显示器
          视频数据流
```

常见消息：

|消息|含义|
|---|---|
|`GST_MESSAGE_ERROR`|发生错误|
|`GST_MESSAGE_WARNING`|警告|
|`GST_MESSAGE_EOS`|流结束|
|`GST_MESSAGE_STATE_CHANGED`|状态变化|

例如：

```
GstBus* bus = gst_element_get_bus(pipeline);

GstMessage* msg = gst_bus_timed_pop_filtered(
    bus,
    GST_CLOCK_TIME_NONE,
    static_cast<GstMessageType>(
        GST_MESSAGE_ERROR | GST_MESSAGE_EOS
    )
);
```

这里的 `GST_CLOCK_TIME_NONE` 表示无限等待消息，适用于简单的单管线示例。

我们的项目管理多路管线，主程序需要轮询各路消息，避免等待其中一路时阻塞其他通道。

这个知识点与我们前两轮长测失败有直接关系，后面会结合真实故障讲解。

---

### 8. Queue：GStreamer 如何实现多线程？

这部分很重要。

很多人第一次接触 GStreamer，会认为管线中的每个元素都对应一个独立线程。

实际上并非如此。

例如：

```
Source → FilterA → FilterB → Sink
```

在典型的推送模式下，如果中间没有线程边界，这些操作可能由同一个流线程连续执行。

```
线程1：
采集 → 处理A → 处理B → 显示
```

假设显示需要等待，就可能反过来阻塞采集。

加入 `queue` 后：

```
Source → FilterA → queue → FilterB → Sink
```

形成新的线程边界：

```
线程1                         线程2
┌────────────────┐           ┌────────────────┐
│ Source→FilterA │──→ 队列 ──→│ FilterB→Sink   │
└────────────────┘           └────────────────┘
```

`queue` 会创建独立的输出任务，让上下游能够并行工作。

当然，部分元素内部也会自行创建工作线程，例如硬件编解码器。

#### 队列满了怎么办？

假设：

- 上游每秒产生 30 帧。
- 下游每秒只能处理 20 帧。

如果不限制队列，每秒就会多积压 10 帧。

10 秒之后，队列中已经积压了 100 帧，画面延迟越来越大。

GStreamer 的 `queue` 可以配置不同的处理策略：

|参数|行为|
|---|---|
|`leaky=no`|队列满后阻塞上游|
|`leaky=upstream`|丢弃新到达的数据|
|`leaky=downstream`|丢弃队列中较旧的数据|

我们项目的实时视频场景更关注最新画面，所以大量使用类似下面的配置：

```
queue max-size-buffers=2
      max-size-bytes=0
      max-size-time=0
      leaky=downstream
```

表示：

- 最多缓存两帧。
- 不使用字节数和时间作为额外容量限制。
- 队列满时丢弃较旧的数据。

这就是项目中**低延迟设计**的一部分。

需要注意，丢帧策略通常应用于原始视频帧。随意丢弃 H.264 压缩帧可能破坏帧间依赖，造成花屏。

---

## 四、一个视频流如何同时显示和推流？

前面已经讲了如何串联多个模块，但我们的项目还有一个需求：

同一张画面既要显示，又要编码推流。

这里需要使用 `tee` 元素。

### 1. tee 实现分支

```
                         ┌──→ 显示
摄像头 → 解码 → 画框 → tee
                         └──→ 编码 → 推流
```

对应管线：

```
gst-launch-1.0 videotestsrc \
    ! tee name=t \
    t. ! queue ! autovideosink \
    t. ! queue ! fakesink
```

其中：

- `name=t` 给 tee 元素命名。
- `t.` 表示从这个 tee 引出一个分支。
- `fakesink` 接收并丢弃数据，常用于测试。

### 2. 为什么 tee 后面每个分支都要加 queue？

如果没有 queue：

```
                    ┌──→ GPU显示
视频帧 ──→ tee ─────┤
                    └──→ 网络推流（阻塞）
```

网络推流发生阻塞时，可能导致整个视频流无法继续向前执行。

加入 queue：

```
                    ┌──→ queue ──→ GPU显示
视频帧 ──→ tee ─────┤
                    └──→ queue ──→ 网络推流
```

各分支拥有独立的下游执行任务，再结合队列容量和丢弃策略，降低相互阻塞的影响。

**这就是面试中常被问到的 GStreamer 多分支解耦问题。**

---

## 五、GStreamer 的四种运行状态

GStreamer 使用状态机管理元素的生命周期。

```
    NULL
      ↕
    READY
      ↕
    PAUSED
      ↕
   PLAYING
```

|状态|作用|
|---|---|
|NULL|初始状态，释放运行资源|
|READY|准备基本资源，例如打开设备|
|PAUSED|建立数据处理条件、协商格式，非实时管线通常进行预滚|
|PLAYING|正常运行、按时钟处理数据|

启动管线：

```
gst_element_set_state(pipeline, GST_STATE_PLAYING);
```

停止管线：

```
gst_element_set_state(pipeline, GST_STATE_NULL);
```

即使直接从 NULL 设置为 PLAYING，内部也会经过中间状态。

某些状态切换是异步完成的，也可能失败或阻塞。

### 结合项目中真实发生的故障

我们早期的视频管线大致如下：

```
                 ┌──→ queue → appsink（预览）
文件 → 解码 → tee
                 └──→ queue → MPP编码 → RTSP
```

文件播放结束后，程序检测到预览分支结束，就开始关闭整个管线。

但是此时：

- 预览分支已经结束。
- 编码器中可能还有尚未输出的帧。
- RTSP 下游可能仍在处理数据。

此时提前执行：

```
gst_element_set_state(pipeline, GST_STATE_NULL);
```

就可能在状态切换和编码器排空过程中发生相互等待，导致主线程卡死。

后来我们将正常文件循环的关闭条件改为监听整条管线的总线 EOS 消息，等待所有相关分支结束，再执行关闭。

修正后完成了 2369 次自然文件循环验证，未再出现该类关闭顺序异常。

这就是一个可以用于面试的真实项目故障案例。

---

## 六、C++ 程序如何使用 GStreamer？

实际工程中，主要有两种创建管线的方式。

### 方式一：手动创建元素

```
gst_init(nullptr, nullptr);

GstElement* pipeline = gst_pipeline_new("test");

GstElement* source =
    gst_element_factory_make("videotestsrc", "source");

GstElement* convert =
    gst_element_factory_make("videoconvert", "convert");

GstElement* sink =
    gst_element_factory_make("autovideosink", "sink");

// 添加到管线
gst_bin_add_many(
    GST_BIN(pipeline),
    source, convert, sink,
    nullptr
);

// 连接元素
gst_element_link_many(
    source, convert, sink,
    nullptr
);

// 启动
gst_element_set_state(pipeline, GST_STATE_PLAYING);
```

这种方式比较灵活，适合需要动态控制元素的场景。

### 方式二：通过字符串创建管线

```
GError* error = nullptr;

GstElement* pipeline = gst_parse_launch(
    "videotestsrc ! videoconvert ! autovideosink",
    &error
);
```

创建后同样可以启动：

```
gst_element_set_state(pipeline, GST_STATE_PLAYING);
```

我们的项目大量使用第二种方式，根据 INI 配置和输入类型动态拼接管线字符串。

例如简化后的项目代码：

```
std::string pipeline_desc =
    "v4l2src device=/dev/video0 ! "
    "image/jpeg ! "
    "jpegparse ! "
    "mppjpegdec ! "
    "evinfer ! "
    "evosd ! "
    "tee name=t "
    "t. ! queue ! appsink name=preview "
    "t. ! queue ! mpph264enc ! "
    "h264parse ! rtspclientsink "
    "location=rtsp://127.0.0.1:8554/camera";

GstElement* pipeline =
    gst_parse_launch(pipeline_desc.c_str(), &error);
```

以上代码省略了实际工程中的参数、回调、错误检查和资源清理，重点是理解整个结构。

到这里，你应该已经能够大致看懂项目中的 GStreamer 管线代码了。

---

## 七、回到我们项目的完整管线

现在再看这张图：

```
      USB摄像头 / CSI摄像头 / 文件 / RTSP
                         │
                         ▼
              ┌────────────────────┐
              │ 采集与必要的MPP解码 │
              └──────────┬─────────┘
                         │ GstBuffer
                         ▼
              ┌────────────────────┐
              │      evinfer       │────→ 异步NPU工作池
              │   自定义分析元素    │               │
              └──────────┬─────────┘               │
                         │                         │
                         ▼                         ▼
              ┌────────────────────┐       最近有效检测结果
              │       evosd        │←──────────────┘
              │    RGA检测框绘制   │
              └──────────┬─────────┘
                         │
                         ▼
                        tee
                         │
           ┌─────────────┴─────────────┐
           ▼                           ▼
         queue                       queue
           │                           │
           ▼                           ▼
        appsink                    mpph264enc
           │                           │
           ▼                           ▼
   appsrc（GPU管线）                 h264parse
           │                           │
           ▼                           ▼
      evdmabridge                rtspclientsink
           │                           │
           ▼                           ▼
       glupload                     MediaMTX
           │                           │
           ▼                           ▼
     glvideomixer                   电脑播放器
           │
           ▼
        屏幕显示
```

这里有两个之前没有展开的元素：

- **appsink**：让 C++ 应用程序从 GStreamer 管线中取出数据。
- **appsrc**：让 C++ 应用程序向 GStreamer 管线中送入数据。

我们的项目通过它们将各路独立的采集处理管线与统一的 GPU 视频墙管线连接起来。

这样某路摄像头断开重建时，GPU 视频墙不需要整体重新创建。

---

## 八、本节面试重点

不需要背诵所有 API，下面五个问题必须能够回答。

### 问题1：为什么选择 GStreamer？

> GStreamer 提供模块化的多媒体处理框架，通过标准化的元素、数据格式协商、缓冲区管理和消息机制，可以方便地接入不同视频源及硬件加速模块。同时支持自定义插件，便于扩展 AI 检测等业务功能。

### 问题2：GStreamer 如何实现多线程？

> GStreamer 中多个元素可以运行在同一个流线程中。通过 queue 可以建立新的线程边界，使上下游并行执行。部分硬件编解码插件内部也有自己的工作线程。

### 问题3：如何降低视频延迟？

> 限制队列深度，使用适合实时场景的丢弃旧帧策略，将 AI 推理异步化，并通过硬件加速和 DMA-BUF 内存共享减少处理耗时与数据复制。

### 问题4：如何同时实现显示和推流？

> 使用 tee 将视频流拆分为预览和编码推流两个分支，每个分支配置独立的 queue，降低分支之间的阻塞影响。预览通过 appsink 和 appsrc 接入统一的 GPU 合成管线。

### 问题5：GstBuffer 和 GstMemory 有什么区别？

> GstBuffer 是承载数据引用、时间戳、元数据等信息的缓冲区对象。GstMemory 管理实际数据对应的内存。多个 GstBuffer 可以引用同一块 GstMemory，从而在满足生命周期和访问条件的情况下共享图像数据。

---

## 九、本节理解检查

你先尝试回答以下三个问题，不需要查资料，也不用特别正式。

1. 为什么我们的 AI 推理不能直接放在视频管线中同步执行？加入一个 queue 能否彻底解决这个问题？
2. 假设 MPP 解码器输出 NV12，GPU 也支持 NV12，为什么仍然可能发生协商失败？
3. 假设网络突然发生阻塞，如何设计管线才能尽可能保证本地显示不受影响？

这三个问题分别对应**异步推理、DMA-BUF 内存适配、多线程解耦**，也是我们项目最核心的三个技术点。

下一节我们学习 **V4L2 与 MPP 硬件编解码**，直接进入 RK3588 的硬件部分。