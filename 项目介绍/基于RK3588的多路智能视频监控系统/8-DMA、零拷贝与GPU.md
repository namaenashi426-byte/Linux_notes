# 第八课：DMA-BUF、零拷贝与 GPU 双屏显示

这一课是第二天的最后一课，也是整个项目中**最能体现嵌入式 Linux 多媒体开发深度的一课**。

前面几课我们已经解决了视频采集、硬件解码、图像预处理、目标检测以及异步推理调度的问题。

现在还有一个很关键的问题。

假设 MPP 解码出了一张 1920×1080 的图像，RGA 要使用它，NPU 要使用它，GPU 要显示它，MPP 编码器也要使用它。

这些硬件之间究竟是怎样传递图像的？

如果每经过一个硬件，都让 CPU 把图像复制一遍，那么即使所有计算都使用了硬件加速，系统性能也未必理想。

这正是本课要解决的问题。

---

## 一、本课对应的简历内容

先回顾一下我们项目中值得写进简历的一项工作。

> 基于 DMA-BUF 实现多媒体硬件间的缓冲区共享，自研 GStreamer 格式适配插件，解决 MPP 与 GPU 显示链路的格式协商问题，通过 EGL 外部纹理导入优化多路视频显示性能。

以及另一项工作。

> 基于 OpenGL ES 实现多路视频合成，结合 Qt 与 Wayland 实现 HDMI 视频墙及 MIPI 触控控制台，支持动态切换显示布局。

学完这一课，你应该能够解释以下问题。

- 什么是 DMA？什么是 DMA-BUF？
- 为什么传递一个文件描述符就能够共享一张图片？
- DMA-BUF 和物理连续内存、CMA、IOMMU 有什么关系？
- 零拷贝到底省去了哪些拷贝？
- 为什么使用了 DMA-BUF，CPU 占用率仍然可能很高？
- GPU 如何直接读取 RGA 输出的图像？
- 为什么项目需要自己编写一个格式适配插件？
- HDMI 和 MIPI 如何实现不同内容的显示？
- 我们怎么证明优化确实生效了？

其中前七个问题是本课的重点。

---

# 二、为什么需要零拷贝

## 2.1 一张图片究竟有多大

以我们项目中最常见的 1080p NV12 图像为例。

根据第五课讲过的 NV12 格式，其数据量为：

```
1920 × 1080 × 1.5
= 3,110,400 Bytes
≈ 2.97 MiB
```

假设视频为 25fps。

|视频规模|每秒原始图像数据量|
|---|--:|
|一路 1080p25|约 78 MB/s|
|三路 1080p25|约 233 MB/s|
|四路 1080p25|约 311 MB/s|
|八路 1080p25|约 622 MB/s|
|一路 4K25|约 311 MB/s|

注意，这里还没有进行任何图像处理。

假设八路视频每帧额外执行一次完整的 `memcpy()`。

```
memcpy(dst, src, 1920 * 1080 * 3 / 2);
```

CPU 需要读取源数据，再写入目标位置。

理论上的数据读写量就达到了：

```
读取：622 MB/s
写入：622 MB/s

合计：约 1.24 GB/s
```

实际 DDR 流量还会受到缓存策略、内存访问方式等因素影响。

如果每张图片经过多个处理模块时都进行一次复制，额外的数据移动会非常可观。

更何况我们的 RK3588 上，还有其他硬件在同时访问内存。

```
               DDR 内存
                  │
    ┌─────┬─────┬─┴───┬─────┬─────┐
    │     │     │     │     │     │
   CPU   GPU   NPU   RGA   MPP   ISP
```

这些硬件共享系统内存带宽。

因此，嵌入式多媒体系统的优化有两个重要方向。

1. 让专用硬件承担适合它的计算任务。
2. 减少硬件之间不必要的数据移动。

前面几课主要解决第一点，这一课重点解决第二点。

---

# 三、从 DMA 到 DMA-BUF

## 3.1 DMA 是什么

你在 STM32 或者其他嵌入式平台上应该已经接触过 DMA。

DMA，全称 Direct Memory Access，直接内存访问。

它允许硬件在 CPU 不需要逐字节搬运数据的情况下，访问内存。

在 RK3588 上，可以把之前学过的硬件这样理解。

```
摄像头 / ISP
      │
      │ DMA 写入
      ▼
    DDR 内存
      │
      │ DMA 读取
      ▼
     RGA
      │
      │ DMA 写入
      ▼
    DDR 内存
      │
      │ DMA 读取
      ▼
     GPU
```

CPU 主要负责配置硬件、提交任务、管理缓冲区、处理完成通知。

RGA 自己从内存读取原始图像，完成缩放和颜色转换，再将处理结果写回内存。

这里有个容易混淆的地方。

**使用 DMA 仍然存在数据移动。**

例如 RGA 将一张 NV12 图片转换为 RGB 图片，一定要读取原始图像并写入新的结果。

DMA 能够减少 CPU 搬运数据的负担，但不会让图像处理凭空消失。

---

## 3.2 硬件之间如何共享同一块内存

假设 MPP 已经解码完成，并将图像写入 DDR。

```
DDR
┌───────────────────────────┐
│                           │
│      一张 NV12 图像        │
│                           │
└───────────────────────────┘
```

现在 RGA 要访问这张图片。

最直接的想法是，把这块内存的地址传给 RGA。

但在 Linux 上，地址问题要复杂得多。

我们平时使用的：

```
void *ptr = malloc(size);
```

得到的是进程虚拟地址。

RGA、GPU 等硬件不能直接拿着这个普通用户态指针，就知道应该访问哪一块 DDR。

这里涉及三种地址。

---

## 3.3 虚拟地址、物理地址和 IOVA

### ① CPU 虚拟地址 VA

Virtual Address。

应用程序中使用的指针通常就是虚拟地址。

```
uint8_t *data;
```

CPU 通过 MMU 完成虚拟地址到物理地址的转换。

### ② 物理地址 PA

Physical Address。

对应实际物理内存地址。

### ③ 设备虚拟地址 IOVA

I/O Virtual Address。

部分硬件设备通过 IOMMU 建立自己的地址映射，使用设备侧地址访问实际内存。

三者关系可以这样理解。

```
       CPU                     RGA / GPU
        │                          │
   CPU 虚拟地址                 设备 IOVA
        │                          │
       MMU                       IOMMU
        │                          │
        └──────────┬───────────────┘
                   ▼
              物理内存 PA
```

同一块物理内存，可以被不同设备映射到不同的地址空间。

举个简化的例子。

|使用者|访问地址示例|
|---|---|
|CPU 进程|0x7f12340000|
|RGA|0x80000000|
|GPU|0x50000000|
|对应物理内存|同一组物理页|

以上地址仅用于示意。

所以，共享缓冲区真正需要解决的是，让不同设备能够正确地访问同一块底层内存，并管理它的生命周期与同步关系。

Linux 内核提供了 DMA-BUF 机制来解决这一问题。

参考 [Linux DMA 地址映射机制](https://docs.kernel.org/core-api/dma-api-howto.html)。

---

## 3.4 DMA-BUF 是什么

DMA-BUF 是 Linux 内核提供的跨设备、跨驱动共享缓冲区机制。

它允许一块内存由一个驱动导出，再被其他驱动导入使用。

在用户态，这块共享缓冲区通常表现为一个文件描述符，也就是 fd。

例如：

```
int dma_fd = 12;
```

这里的 12 并非图片地址，也不代表图片大小。

它是当前进程中引用这块 DMA-BUF 对象的文件描述符。

```
用户态

    fd = 12
       │
───────┼────────────────────────
内核态 │
       ▼
  DMA-BUF 对象
       │
       ▼
  实际底层内存
       ▲
       │
 ┌─────┼─────┬─────┐
 │     │     │     │
MPP   RGA   GPU   NPU
```

各个驱动可以通过 DMA-BUF 框架导入这块内存，建立适合自身的 DMA 地址映射。

这也是为什么在 Rockchip 的多媒体开发中，你会频繁看到这种接口。

```
importbuffer_fd(...);
```

```
rknn_create_mem_from_fd(...);
```

```
gst_dmabuf_memory_get_fd(...);
```

它们都与共享底层缓冲区有关。

DMA-BUF 内部还有两个值得认识的角色。

|角色|职责|
|---|---|
|Exporter|管理底层内存并导出 DMA-BUF|
|Importer|导入 DMA-BUF，供对应设备访问|

例如在我们的一条处理路径中，DMA Heap 分配并导出缓冲区，RGA 和 GPU 分别导入使用。

参考 [Linux DMA-BUF 官方文档](https://docs.kernel.org/driver-api/dma-buf.html)。

---

## 3.5 为什么文件描述符可以共享图片

你可能会想到，文件描述符平时用于打开文件、串口、网络连接。

实际上 Linux 的 fd 可以引用很多种内核对象。

```
int fd = open("/dev/video0", O_RDWR);
```

这里引用的是摄像头设备。

```
int fd = socket(...);
```

这里引用的是套接字。

DMA-BUF fd 引用的是一个共享缓冲区对象。

因此，我们可以通过 fd 将一块内存交给其他支持 DMA-BUF 的驱动。

```
传统复制方式

MPP 输出内存
      │
      │ CPU memcpy
      ▼
RGA 输入内存


DMA-BUF 共享方式

MPP 输出内存 ◄──── RGA 直接导入访问
      │
      └──── 通过 fd 引用
```

共享过程中，用户态主要传递的是缓冲区引用，以及图像的格式、宽高等描述信息。

没有必要把几 MB 的图片复制一遍。

注意两个细节。

- 不同 fd 可能指向同一个 DMA-BUF，例如通过 `dup()` 得到的新 fd。
- 不同进程中相同的 fd 数字可能指向完全不同的对象，跨进程需要实际传递文件描述符，例如 Unix 域套接字的 `SCM_RIGHTS`。

我们项目中的大部分共享都发生在同一个进程内。

---

# 四、CMA、DMA Heap 和 IOMMU

这三个概念在 RK3588 的开发资料中经常出现，建议你这次一起掌握。

## 4.1 为什么需要物理连续内存

假设现在申请一块 3 MB 的图像缓冲区。

通过普通的内存分配，应用看到的虚拟地址可以是连续的。

```
虚拟地址

[A][B][C][D]
```

但底层物理页可能分散在不同位置。

```
物理内存

[A]    [C]        [B]    [D]
```

CPU 通过 MMU 可以正常访问它。

某些 DMA 设备受地址寻址能力或硬件设计限制，需要物理连续的内存，或者要求特定的内存布局。

这时就需要合适的分配方式。

---

## 4.2 CMA

CMA，全称 Contiguous Memory Allocator，连续内存分配器。

Linux 可以预留一片支持连续内存分配的区域，在设备需要较大物理连续内存时，从中分配。

```
DDR 内存

┌───────────────────────┐
│ 普通内存               │
├───────────────────────┤
│ CMA 区域               │
│ ┌───────────────────┐ │
│ │ 连续图像缓冲区     │ │
│ └───────────────────┘ │
├───────────────────────┤
│ 普通内存               │
└───────────────────────┘
```

摄像头、视频解码、显示等场景都可能用到 CMA。

CMA 区域在空闲时也可以被适合迁移的内存页利用。

---

## 4.3 IOMMU 的作用

IOMMU 可以把分散的物理内存页映射为设备侧连续的地址空间。

```
设备看到的地址

[A][B][C][D]
       │
     IOMMU
       │
       ▼
物理内存

[A]     [C]     [B]     [D]
```

因此，对于具备相应 IOMMU 或分散聚集访问能力的设备，很多情况下可以使用物理上不连续的内存。

这也是为什么：

**DMA-BUF 不保证物理内存一定连续。**

具体取决于底层分配器和设备能力。

---

## 4.4 DMA Heap

DMA Heap 是 Linux 提供给用户态的 DMA-BUF 分配接口。

我们的项目中就直接使用了它。

打开项目源码 [src/hardware.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/hardware.cpp)。

可以看到以下设备路径。

```
for (auto path : {
    "/dev/dma_heap/cma",
    "/dev/dma_heap/linux,cma",
    "/dev/dma_heap/system-uncached",
    "/dev/dma_heap/system"
}) {
    ...
}
```

项目依次尝试这些 DMA Heap 设备。

核心分配过程可以简化为：

```
int heap_fd = open("/dev/dma_heap/cma", O_RDWR);

dma_heap_allocation_data data{};

data.len = size;
data.fd_flags = O_RDWR | O_CLOEXEC;

ioctl(heap_fd, DMA_HEAP_IOCTL_ALLOC, &data);

int dma_fd = data.fd;
```

这里有两个不同的 fd。

```
heap_fd
    │
    └── 用于向分配器申请内存

dma_fd
    │
    └── 引用申请得到的共享缓冲区
```

有了 `dma_fd`，就可以交给 RGA 等硬件使用。

参考 [Linux DMA-BUF Heaps 官方文档](https://docs.kernel.org/userspace-api/dma-buf-heaps.html)。

### 四个概念的关系

|技术|解决的问题|
|---|---|
|DMA|硬件如何直接访问内存|
|DMA-BUF|不同设备如何共享缓冲区|
|DMA Heap|用户态如何申请 DMA-BUF|
|CMA|如何获得物理连续内存|
|IOMMU|设备地址如何映射到物理内存|

面试时能把这五个概念区分清楚就很好。

---

# 五、项目中是如何使用 DMA-BUF 的

现在回到实际源码。

## 5.1 RGA 如何读取 MPP 解码后的图像

项目中，RGA 导入图像的核心代码位于 [hardware.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/hardware.cpp)。

```
h = i.fd >= 0
    ? importbuffer_fd(i.fd, int(i.size))
    : importbuffer_virtualaddr(i.address, int(i.size));
```

这是第五课见过的一段代码，现在应该可以深入理解它了。

如果上游提供的是 DMA-BUF：

```
importbuffer_fd(i.fd, int(i.size));
```

RGA 直接通过 fd 导入共享内存。

如果只有普通虚拟地址：

```
importbuffer_virtualaddr(i.address, int(i.size));
```

由 RGA 库通过虚拟地址方式完成导入。

后者可能引入额外的地址映射和内存管理开销，具体取决于驱动实现。

随后：

```
wrapbuffer_handle(
    h,
    i.width,
    i.height,
    i.format,
    i.stride,
    i.hstride
);
```

这里告诉 RGA 怎样解释这块内存。

这一步非常重要。

因为 DMA-BUF 本身并不知道自己保存的是图片、音频还是其他数据。

它也不知道：

- 图片宽度；
- 图片高度；
- 像素格式；
- 每行跨度；
- 不同颜色平面的偏移。

**fd 解决的是在哪里访问，图像描述信息解决的是怎样访问。**

这恰好引出了我们后面遇到的 GPU 显示问题。

---

## 5.2 为什么画检测框还要重新申请缓冲区

回顾我们上一课的设计。

```
                  ┌── 异步 NPU 推理
                  │
MPP 解码帧 ────────┤
                  │
                  └── 实时视频输出
```

假设 RGA 直接在 MPP 解码后的原始图像上画框。

```
原始图片
   │
   ├── NPU 正在读取
   │
   └── RGA 同时修改
```

就可能产生数据竞争。

NPU 可能读到画了一半的框，甚至读取到其他通道或后续复用产生的数据。

此外，解码器自身也可能仍然需要某些解码帧作为参考帧。

所以我们在 OSD 阶段采用独立输出缓冲区。

```
               MPP 原始帧 A
                  │
           ┌──────┴──────┐
           │             │
           ▼             ▼
      RGA 预处理       RGA 叠加
           │             │
           ▼             ▼
        RGB 帧 B       NV12 帧 C
           │             │
           ▼         ┌───┴────┐
          NPU        │        │
                    GPU     MPP编码
```

A、B、C 是不同用途的缓冲区。

其中：

- A 保留原始解码内容。
- B 保存模型需要的 RGB 输入。
- C 保存画好检测框的视频。

虽然 RGA 需要生成新的输出图像，但后续 GPU 和 MPP 编码器可以共享 C。

这是我们在数据安全和性能之间做出的取舍。

---

## 5.3 缓冲区如何封装进 GStreamer

我们前面几课讲过：

```
GstBuffer
    ├── GstMemory
    ├── PTS / DTS
    └── GstMeta
```

现在要让 GStreamer 管理我们自己申请的 DMA-BUF。

项目中的 `dma_buffer()` 函数完成了这个工作。

先看第一部分。

```
int fd = dup(dma->fd);

GstAllocator *a = gst_dmabuf_allocator_new();

GstMemory *m =
    gst_dmabuf_allocator_alloc(a, fd, dma->size);
```

这里有两个知识点。

### 为什么需要 dup？

因为 GStreamer 管理的 `GstMemory` 在释放时，会负责关闭交给它的 fd。

但是我们自己的缓冲池也需要持有原来的 fd。

因此通过：

```
dup(dma->fd);
```

新建一个文件描述符引用。

```
原始 fd = 12 ─────┐
                  ├── 同一个 DMA-BUF
复制 fd = 19 ─────┘
```

两个 fd 都可以访问同一块底层内存，各自管理自己的关闭时机。

`dup()` 不会复制图像数据。

### gst_dmabuf_allocator_alloc() 做了什么？

在这里，它把已有的 DMA-BUF fd 包装成一个 GStreamer 可以识别和管理的 `GstMemory`。

随后：

```
GstBuffer *b = gst_buffer_new();

gst_buffer_append_memory(b, m);
```

最终得到：

```
GstBuffer
    │
    └── GstMemory
            │
            └── DMA-BUF fd
                    │
                    └── DDR 中的 NV12 图像
```

这样我们自己的硬件缓冲区就接入了 GStreamer 管线。

---

## 5.4 一个很容易被忽略的生命周期问题

仅仅 `dup()` 还不够。

假设我们的缓冲池中有一块内存 A。

```
缓冲池
[A][B][C][D]
```

RGA 将当前帧写入 A，然后交给 GPU。

```
A ──────► GPU 正在使用
```

此时应用如果认为当前帧处理完成，就把 A 放回缓冲池，下一张图片可能立即覆盖 A。

```
RGA 写入下一帧 ──► A ◄── GPU 读取上一帧
```

即使 DMA-BUF 对象没有被释放，画面依然可能损坏。

原因是：

**内存仍然存在，与内存内容仍然属于当前帧，是两个问题。**

我们项目用下面这段代码解决了缓冲池所有权问题。

```
auto *owner = new std::shared_ptr<Dma>(dma);

gst_mini_object_set_qdata(
    GST_MINI_OBJECT(m),
    g_quark_from_static_string("ev-dma-owner"),
    owner,
    [](gpointer p) {
        delete static_cast<std::shared_ptr<Dma> *>(p);
    }
);
```

这段代码看起来有些复杂，拆开就很好理解。

第一步，增加一次 `shared_ptr` 所有权引用。

第二步，把这个引用附加在 `GstMemory` 对象上。

第三步，等 `GstMemory` 真正销毁时，通过回调释放这个引用。

```
缓冲池槽位 A
      ▲
      │ shared_ptr
      │
   GstMemory
      ▲
      │
 ┌────┴────┐
 │         │
GPU分支   编码分支
```

只要下游仍然持有这块 `GstMemory`，对应缓冲池槽位就不会被提前回收复用。

为什么绑定在 `GstMemory` 上？

因为不同的 `GstBuffer` 可以共享相同的 `GstMemory`。

即使某个 `GstBuffer` 已经释放，底层像素内存还可能被其他对象使用。

这也是上一课缓冲区生命周期管理的进一步延伸。

当然，硬件异步任务是否已经完成，还需要依赖相应的同步机制。

---

# 六、CPU 缓存一致性与硬件同步

这一节不要求深入到 Linux 驱动源码，但一定要理解问题所在。

## 6.1 为什么共享内存仍然可能读到错误的数据

假设 CPU 修改了一块内存中的图像数据。

```
CPU
 │
 ▼
CPU Cache
 │
 ▼
DDR
```

CPU 的写入可能暂时存在 Cache 中，尚未写回 DDR。

如果某个硬件此时直接读取 DDR，而平台没有自动保证这次访问的缓存一致性，就可能读取到旧数据。

反过来也一样。

```
RGA 写入 DDR 新数据

CPU Cache 中仍保留旧数据
```

CPU 随后读取时，就可能得到过期内容。

所以，CPU 与硬件共享 DMA-BUF 时，需要遵守平台的缓存同步要求。

---

## 6.2 项目中的真实代码

打开 [src/runtime.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/runtime.cpp)。

我们默认的 RKNN 输入路径中，存在这样的操作。

```
dma_buf_sync sync{};

sync.flags =
    DMA_BUF_SYNC_START |
    DMA_BUF_SYNC_READ;

ioctl(fd, DMA_BUF_IOCTL_SYNC, &sync);
```

接着调用：

```
rknn_inputs_set(ctx, 1, &input);
```

结束后：

```
sync.flags =
    DMA_BUF_SYNC_END |
    DMA_BUF_SYNC_READ;

ioctl(fd, DMA_BUF_IOCTL_SYNC, &sync);
```

以上是简化后的逻辑。

为什么这里需要同步？

因为我们的处理过程是：

```
RGA 将预处理结果写入 RGB 缓冲区
                │
                ▼
     CPU / RKNN Runtime 读取
                │
                ▼
          RKNN 模型输入
```

CPU 读取前后，通过 DMA-BUF 提供的同步接口标记访问区间，让底层驱动完成必要的缓存维护。

具体是否需要执行缓存刷新、失效操作，由对应的内存类型和平台决定。

---

## 6.3 缓存同步和任务同步有什么区别

这是一个面试加分点。

假设 RGA 还没有完成图像缩放，GPU 就开始读取结果。

即使所有缓存都是一致的，GPU 仍然可能读到一张没有处理完成的图片。

因此有两类不同的问题。

|问题|解决机制|
|---|---|
|CPU 和硬件看到的数据是否一致|Cache 同步|
|上一个硬件是否已经执行完成|任务同步、Fence 等机制|
|缓冲区是否仍然有效|引用计数、生命周期管理|

项目中的 RGA 调用使用了 `IM_SYNC` 同步模式。

```
improcess(
    ...,
    IM_SYNC
);
```

调用成功返回后，当前 RGA 操作已经完成，程序再继续使用输出。

在一些更复杂的异步多媒体系统中，还会使用 `dma-fence` 表示硬件任务完成状态。

注意，`DMA_BUF_IOCTL_SYNC` 主要用于 CPU 访问期间的缓存一致性管理，不能直接替代硬件完成等待和互斥控制。

---

# 七、零拷贝到底是什么意思

学到这里，我们终于可以给项目中的零拷贝下一个更准确的定义了。

## 7.1 mmap 是否属于拷贝

例如：

```
void *ptr = mmap(
    nullptr,
    size,
    PROT_READ | PROT_WRITE,
    MAP_SHARED,
    dma_fd,
    0
);
```

`mmap()` 建立一段用户态虚拟地址映射。

```
CPU 虚拟地址
      │
      │ mmap
      ▼
DMA-BUF 底层内存
```

正常的共享映射本身不需要把整张图片再复制一遍。

所以：

```
mmap(...)
```

不等于：

```
memcpy(...)
```

但如果映射后执行：

```
memcpy(other_buffer, ptr, size);
```

就发生了实际的数据复制。

即使没有 `memcpy()`，CPU 逐像素遍历图片也会产生内存访问和计算开销。

---

## 7.2 gst_buffer_copy() 是否复制了整张图片

我们在项目的 [src/main.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/main.cpp) 中有这样一段代码。

```
GstBuffer *buffer =
    gst_buffer_copy(gst_sample_get_buffer(sample));

GST_BUFFER_PTS(buffer) = GST_CLOCK_TIME_NONE;
GST_BUFFER_DTS(buffer) = GST_CLOCK_TIME_NONE;
```

看到 `copy`，你可能会认为这里破坏了零拷贝。

实际上，普通的 `gst_buffer_copy()` 在底层内存允许共享时，会复制缓冲区对象及相关信息，同时引用原来的 `GstMemory`。

```
原始 GstBuffer              新 GstBuffer
      │                          │
      ├── 原始 PTS               ├── 新 PTS
      │                          │
      └──────────┬───────────────┘
                 ▼
            同一 GstMemory
                 │
                 ▼
            同一张图片
```

对于不能共享的内存，GStreamer 也可能产生实际复制，因此仍然需要结合内存类型判断。

我们这里之所以需要新的 Buffer 对象，是因为不同摄像头管线的时间戳起点可能不同。

将图片送入独立的视频墙管线时，需要重新管理时间戳，同时尽量保留底层图像内存。

如果明确需要复制底层数据，则可以使用：

```
gst_buffer_copy_deep(buffer);
```

参考 [GStreamer GstBuffer 官方说明](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html)。

---

## 7.3 我们实现了全链路零拷贝吗

**没有。这个问题面试时一定要如实回答。**

逐段来看。

|数据路径|当前实现|
|---|---|
|MPP 解码 → RGA|支持 DMA-BUF 导入|
|RGA → 模型 RGB 输入|RGA 硬件生成新图像|
|RGB → RKNN|默认使用 `rknn_inputs_set`，存在 Runtime 复制|
|原始图像 → OSD 输出|RGA 写入独立缓冲区|
|OSD 输出 → GPU|已验证 DMA-BUF 外部纹理导入|
|OSD 输出 → 编码分支|共享缓冲区引用，编码器内部行为需单独验证|
|USBFS 采集 → 管线|用户态组帧及管道传输存在数据复制|

我们还尝试过：

```
rknn_create_mem_from_fd(...)
```

让 RKNN 直接绑定 DMA-BUF 输入。

但在本项目已有的测试条件下，该方案没有带来预期的吞吐收益，因此保留了默认输入方式。

这也说明了一件事。

**零拷贝是一种优化手段，最终仍然要通过性能测试决定是否采用。**

---

# 八、GPU 如何显示一张 DMA-BUF 图片

下面进入这一课最有项目特色的部分。

## 8.1 GPU 在我们项目中负责什么

回顾一下 RK3588 上几个硬件的职责。

|硬件|在项目中的工作|
|---|---|
|MPP|视频编解码|
|RGA|图像预处理、颜色转换、检测框绘制|
|NPU|目标检测|
|Mali-G610 GPU|多路视频缩放、合成与渲染|
|VOP2|显示输出相关的硬件处理与扫描输出|

例如三路视频显示在一个 HDMI 屏幕上。

```
┌─────────────────┬─────────────────┐
│                 │                 │
│    USB 摄像头1   │    CSI 摄像头    │
│                 │                 │
├─────────────────┼─────────────────┤
│                 │                 │
│    USB 摄像头2   │     统计信息     │
│                 │                 │
└─────────────────┴─────────────────┘
```

我们需要把三张独立的视频图像缩放后放到指定位置，再将统计信息合成进去。

这个过程非常适合 GPU。

当然，RGA 也能够进行部分图像合成操作。但我们的系统已经使用 RGA 进行 AI 预处理与 OSD，通过 GPU 承担视频墙，可以分散硬件负载，并利用已有的 GStreamer GL 组件。

---

## 8.2 OpenGL ES 是什么

OpenGL ES 是面向嵌入式设备的图形 API。

它允许应用调用 GPU 进行图形绘制。

我们通常使用 GPU 绘制三角形、模型、纹理等内容。

对于视频显示，可以把一张视频帧看成一张纹理。

```
一张视频图片
      │
      ▼
   GPU 纹理
      │
      ▼
  映射到矩形区域
      │
      ▼
   屏幕画面
```

如果有四路视频，就可以分别将四张纹理绘制到不同区域。

```
纹理 A ──► 左上角矩形
纹理 B ──► 右上角矩形
纹理 C ──► 左下角矩形
纹理 D ──► 右下角矩形
```

我们项目通过 GStreamer 的 OpenGL 插件完成这些工作。

没有从零编写整套 OpenGL ES 渲染器和 Shader。

这是面试时需要明确的自主实现边界。

---

## 8.3 EGL 是什么

OpenGL ES 主要提供渲染能力。

但是它还需要解决一些平台相关的问题。

例如：

- 怎样创建 GPU 渲染上下文？
- 怎样把 GPU 渲染结果送到窗口？
- 怎样让 GPU 使用来自其他硬件的图像缓冲区？

EGL 就负责连接图形 API 与底层平台资源。

我们可以暂时记住下面几个对象。

|对象|作用|
|---|---|
|EGLDisplay|与底层显示平台的连接|
|EGLContext|OpenGL ES 渲染上下文|
|EGLSurface|渲染目标，例如窗口表面|
|EGLImage|在不同图形与硬件接口间共享图像资源|

其中，这次优化最重要的是 `EGLImage`。

---

## 8.4 传统的 GPU 上传方式

假设在普通 CPU 内存中有一张 RGB 图片。

一般可以通过类似以下方式上传到 GPU 纹理。

```
glTexImage2D(
    GL_TEXTURE_2D,
    0,
    GL_RGB,
    width,
    height,
    0,
    GL_RGB,
    GL_UNSIGNED_BYTE,
    data
);
```

可以把这类路径简化理解成：

```
CPU 可访问的图像数据
          │
          │ 纹理上传
          ▼
      GPU 纹理资源
          │
          ▼
       GPU 渲染
```

如果原始图像本来就是 RGA 输出的 DMA-BUF，再把它映射到 CPU 侧，并通过传统上传方式送给 GPU，就可能产生额外开销。

尤其是多路 1080p 视频。

这正是我们项目早期遇到的情况。

---

## 8.5 EGLImage 外部纹理导入

通过 EGL 提供的 DMA-BUF 导入扩展，可以根据缓冲区信息创建 `EGLImage`。

以下是原理示意代码，实际项目由 GStreamer GL 插件完成相应调用。

```
EGLImageKHR image = eglCreateImageKHR(
    display,
    EGL_NO_CONTEXT,
    EGL_LINUX_DMA_BUF_EXT,
    nullptr,
    attributes
);
```

其中 `attributes` 包含：

```
图片宽高
DRM 像素格式
DMA-BUF fd
各平面 offset
各平面 stride
modifier
```

随后将它绑定到外部纹理。

```
glBindTexture(
    GL_TEXTURE_EXTERNAL_OES,
    texture
);

glEGLImageTargetTexture2DOES(
    GL_TEXTURE_EXTERNAL_OES,
    image
);
```

最终得到：

```
RGA 输出 DMA-BUF
        │
        │ EGL 导入
        ▼
     EGLImage
        │
        │ 绑定
        ▼
   External OES 纹理
        │
        ▼
     GPU 采样渲染
```

GPU 可以通过导入的图像资源直接采样，避免应用侧重新映射并上传整张图片。

这条路径是本项目 GPU 性能优化的核心。

相关标准可参考 [EGL DMA-BUF 导入扩展](https://registry.khronos.org/EGL/extensions/EXT/EGL_EXT_image_dma_buf_import.txt) 和 [OpenGL ES 外部纹理扩展](https://registry.khronos.org/OpenGL/extensions/OES/OES_EGL_image_external.txt)。

---

# 九、项目中遇到的真实难题：MPP 输出为什么无法直接交给 GPU

这部分建议重点掌握。

这是一个很适合在面试中讲述的技术问题，有明确的现象、排查过程、源码实现以及性能数据。

## 9.1 最初的设计

我们最开始希望使用这样一条管线。

```
mppvideodec
      │
      ▼
   glupload
      │
      ▼
glcolorconvert
      │
      ▼
 glimagesink
```

MPP 支持 DMA-BUF。

GPU 也具备 DMA-BUF 导入能力。

按理说，两者应该能够直接连接。

但实际测试中出现了两种情况。

第一种，显式要求 DMA-BUF 传输时，格式协商失败。

第二种，放宽格式条件后，屏幕可以正常显示，但 CPU 占用率偏高。

为什么两端都支持 DMA-BUF，仍然不能顺利连接？

问题出在图像描述方式和实际导入能力上。

---

## 9.2 GStreamer Caps 再认识

第二课讲过 Caps 是媒体格式的描述。

例如：

```
video/x-raw,
format=NV12,
width=1920,
height=1080
```

它告诉下游：

这是一张 1920×1080 的 NV12 图片。

但是，如果图片存在 DMA-BUF 中，GPU 还需要了解更具体的内存布局。

新版 GStreamer 在 DMA-BUF 协商中支持这样的描述。

```
video/x-raw(memory:DMABuf),
format=DMA_DRM,
drm-format=NV12,
width=1920,
height=1080
```

这里多出了三个关键信息。

### memory:DMABuf

明确说明缓冲区采用 DMA-BUF 内存。

### format=DMA_DRM

说明实际图像格式使用 DRM 格式体系描述。

这里的 DRM 是 Direct Rendering Manager，即 Linux 图形显示子系统中的 DRM。

### drm-format=NV12

说明实际像素排列采用 NV12 对应的 DRM FourCC 格式。

这里还可能涉及 Modifier。

---

## 9.3 什么是 Modifier

同样是 NV12 图片，其物理内存布局也可能不同。

最简单的线性布局：

```
第0行 YYYYYYYYYYYYY
第1行 YYYYYYYYYYYYY
第2行 YYYYYYYYYYYYY
...
第0行 UVUVUVUVUVUV
第1行 UVUVUVUVUVUV
```

但为了提高图像处理效率，有些硬件会采用特殊布局。

例如：

- Tiled 分块排列；
- AFBC 图像压缩；
- 其他厂商专用压缩布局。

它们虽然都可以表示相同的像素内容，但是实际存储方式不同。

Modifier 就是用来描述这类布局特征的。

如果 GPU 把一张 AFBC 压缩图片当成普通线性 NV12 读取，很可能出现花屏或者导入失败。

我们项目的适配范围明确限定为：

**线性 NV12 DMA-BUF。**

没有擅自将未知压缩格式伪装成普通 NV12。

参考 [GStreamer DMA-BUF 格式协商设计](https://gstreamer.freedesktop.org/documentation/additional/design/dmabuf.html)。

---

## 9.4 为什么还要考虑 Stride 和 Offset

假设图片分辨率是：

```
1920 × 1080
```

你可能会认为 UV 平面的起始位置一定是：

```
uv_offset = 1920 * 1080;
```

但是硬件通常有对齐要求。

例如在我们的 OSD 输出中，对高度进行 16 对齐。

```
1080 → 1088
```

实际缓冲区布局可能如下。

```
┌─────────────────────────┐
│                         │
│       Y 有效数据         │
│        1080 行           │
│                         │
├─────────────────────────┤
│       对齐填充 8 行      │
├─────────────────────────┤
│                         │
│       UV 数据            │
│                         │
└─────────────────────────┘
```

这时 UV 平面的起始偏移为：

```
uv_offset = 1920 * 1088;
```

两个结果相差：

```
1920 × 8 = 15360 字节
```

如果用错偏移，GPU 会读取错误位置的色度数据。

有时表现为：

- 画面颜色异常；
- 底部出现绿色条带；
- 图像错位；
- 图像导入失败。

这里的关键参数要记清楚。

|参数|含义|
|---|---|
|width|有效图像宽度|
|height|有效图像高度|
|stride|相邻两行在内存中的字节间距|
|hstride|分配或对齐后的高度|
|offset|某个图像平面相对于缓冲区起点的偏移|

所以项目中需要显式保存 `GstVideoMeta`。

```
gsize offsets[] = {
    0,
    gsize(stride) * hs
};

gint strides[] = {
    stride,
    stride
};
```

然后调用：

```
gst_buffer_add_video_meta_full(...);
```

将这些信息附加到视频帧上。

---

# 十、自研插件 evdmabridge

## 10.1 这个插件到底做了什么

我们自己编写了一个 GStreamer 插件。

```
evdmabridge
```

源码位于 [src/plugins.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/plugins.cpp)。

它的输入输出可以简化为：

```
输入

video/x-raw,
format=NV12

        │
        ▼
   evdmabridge
        │
        ▼

输出

video/x-raw(memory:DMABuf),
format=DMA_DRM,
drm-format=NV12
```

底层图像数据保持不变。

```
输入 Caps                输出 Caps
   NV12                  DMA_DRM
     │                       │
     └──────────┬────────────┘
                ▼
           同一 GstMemory
                │
                ▼
           同一 DMA-BUF
```

它解决的是旧版 Rockchip 多媒体插件输出描述和新版 GStreamer GL 输入描述之间的兼容问题。

---

## 10.2 为什么不能直接使用 capsfilter

你可能会想到：

既然只是修改 Caps，直接写下面这段不就行了吗？

```
! video/x-raw(memory:DMABuf),format=DMA_DRM,...
```

问题是 `capsfilter` 只能提出约束条件。

如果上游声明自己提供的是：

```
format=NV12
```

下游要求：

```
format=DMA_DRM
```

两端协商时可能根本找不到共同接受的格式。

我们需要一个能够明确表达输入与输出格式关联关系的元素。

这就是 `evdmabridge` 的作用。

---

## 10.3 插件的三个核心函数

它同样基于上一课讲过的 `GstBaseTransform`。

```
t->transform_caps = dma_caps;
t->set_caps = dma_set_caps;
t->transform_ip = dma_frame;
```

### 第一部分：transform_caps

负责输入输出格式之间的映射。

核心逻辑为：

```
gst_structure_set(
    s,
    "format",
    G_TYPE_STRING,
    "DMA_DRM",
    nullptr
);
```

并添加：

```
"drm-format", G_TYPE_STRING, "NV12"
```

以及：

```
gst_caps_features_new(
    "memory:DMABuf",
    nullptr
);
```

这样下游就知道，这个元素可以输出符合要求的 DMA-BUF 图像。

实际实现还支持反向查询，以便上下游协商。

### 第二部分：set_caps

负责确定格式时的检查。

例如：

```
if (afbc || rfbc)
    return FALSE;
```

遇到当前实现不支持的压缩布局就拒绝协商。

### 第三部分：transform_ip

每帧到来时，执行真实缓冲区检查。

```
validate_linear_nv12(
    buf,
    p->width,
    p->height
);
```

检查内容包括：

- `GstVideoMeta` 是否存在；
- 实际格式是否为 NV12；
- 是否为两个颜色平面；
- 宽高是否正确；
- Y、UV 平面跨度是否满足要求；
- UV 偏移是否合理；
- 是否只包含一个 DMA-BUF 类型的 `GstMemory`；
- 最后一个平面是否超出缓冲区范围。

其中一个关键检查是：

```
gst_is_dmabuf_memory(
    gst_buffer_peek_memory(b, 0)
);
```

它用于确认底层确实属于 DMA-BUF 类型。

通过验证后：

```
return GST_FLOW_OK;
```

不需要遍历像素，也不需要生成新的图像。

这里限定单个 DMA-BUF 承载两个 NV12 平面，属于我们当前插件的实现范围。其他系统也可能采用两个独立 fd 分别承载 Y、UV。

---

# 十一、真正的性能问题：显示成功却仍然发生 CPU 上传

完成 `evdmabridge` 之后，视频终于可以正常显示了。

如果只观察屏幕，很可能到这里就认为问题已经解决。

但我们进一步开启了 GStreamer 的 GL 调试日志。

结果发现，自动协商路径内部仍然使用了：

```
Raw Data DRM
```

即发生了 CPU 映射及上传路径。

这意味着：

```
DMA-BUF
   │
   ▼
evdmabridge
   │
   ▼
glupload
   │
   ├── CPU 映射、上传
   │
   ▼
GPU 纹理
```

即使输入是 DMA-BUF，下游也可能选择开销较高的兼容路径。

**DMA-BUF 存在，只能证明具备共享条件，无法证明 GPU 最终采用了直接导入。**

---

## 11.1 排查 GPU 的真实导入能力

为了确认问题，我们编写了 EGL 探测程序。

源码为 [tools/egl_probe.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/tools/egl_probe.cpp)。

实测得到几个关键信息。

```
NV12 modifier = 0

external_only = 1

GL_OES_EGL_image_external 可用
```

其中：

```
modifier = 0
```

表示这里探测的 NV12 布局为线性布局。

而：

```
external_only = 1
```

是本次排查的关键。

它说明这块板子当前的 EGL 驱动对于该 NV12 格式和 Modifier 组合，需要通过外部纹理方式采样。

因此适合使用：

```
GL_TEXTURE_EXTERNAL_OES
```

这就是为什么普通纹理协商路径无法获得我们期望的直接导入效果。

---

## 11.2 强制使用 external-oes

我们在 `glupload` 后面加入了这样的格式约束。

```
video/x-raw(memory:GLMemory),
format=RGBA,
texture-target=external-oes
```

这里有一个看起来矛盾的地方。

输入明明是 NV12，为什么输出写成 RGBA？

因为这里描述的是 GL 侧对外提供的纹理采样格式。

外部纹理可以由 GPU 驱动在采样过程中完成相应的颜色处理，向后续图形处理提供 RGBA 形式的采样结果。

这并不意味着 CPU 必须先创建一张完整的 RGBA 图片。

我们希望得到的最终路径是：

```
NV12 DMA-BUF
       │
       ▼
  evdmabridge
       │
       ▼
   glupload
       │
       │ EGLImage 导入
       ▼
External OES 纹理
       │
       ▼
glcolorconvert
       │
       ▼
glvideomixer
```

---

## 11.3 为什么直接写进管线仍然失败

这一点很有工程价值。

如果直接在字符串管线中写死：

```
glupload !
video/x-raw(memory:GLMemory),
format=RGBA,
texture-target=external-oes
```

在我们这块板子的实际环境中，静态连接阶段出现了失败。

排查发现，在管线刚构建时，还没有可供完整能力查询的 EGL 上下文。

此时 `glupload` 无法依据 Mali 的实际导入能力完成固定 NV12 DRM 格式到外部 RGBA 纹理的映射。

我们的解决办法是分两步设置。

第一步，先构建宽松的管线连接。

```
"... ! glupload ! capsfilter name=glimport0 "
"! glcolorconvert ! mix.sink_0";
```

第二步，在管线成功构建之后、进入播放状态之前，再设置外部纹理约束。

```
auto *caps = gst_caps_from_string(
    "video/x-raw(memory:GLMemory),"
    "format=RGBA,"
    "texture-target=external-oes"
);
```

```
g_object_set(
    filter,
    "caps",
    caps,
    nullptr
);
```

然后让运行时协商结合实际的 GL 上下文完成导入。

```
gst_element_set_state(
    wall,
    GST_STATE_PLAYING
);
```

这部分实际代码位于 [main.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/main.cpp) 的视频墙构建部分。

---

## 11.4 如何证明直接导入生效

我们重新开启 GL 跟踪。

四路视频、约 5 秒测试中，得到以下记录。

```
DirectDmabufExternal 成功：495 次

Raw Data 上传成功：0 次
```

这就比单纯看到屏幕出图更有说服力了。

同时，我们还做了以下验证。

1. 单元测试检查适配前后是否保持同一个 `GstMemory`。
2. 实际 MPP 解码链路验证能够正常运行并结束。
3. EGL 探测验证格式及外部纹理支持能力。
4. GL 日志确认实际采用的上传路径。
5. 相同输入条件下对比 CPU、帧率和延迟。

完整项目记录见 [DMA-BUF 到 Mali GL 的真实路径](D:/EDA/1-Linux Projects/rk3588-edgevision/docs/experiments/dmabuf-gl.md)。

---

# 十二、优化效果有多大

这部分就是简历中的性能依据。

我们使用相同的 1080p25 H.264 文件作为输入，每路独立解码，同时开启三 NPU 上下文、检测、视频墙和逐路编码发布。

每个配置测试 90 秒。

|测试配置|系统 CPU 平均占用|最差通道内部延迟 p95|
|---|--:|--:|
|四路，优化前|27.3%|14.15 ms|
|四路，优化后|18.3%|12.61 ms|
|八路，优化前|46.2%|21.65 ms|
|八路，优化后|33.7%|15.33 ms|

八路情况下：

```
CPU 占用率

优化前  ███████████████████████  46.2%
优化后  █████████████████        33.7%
```

相对下降：

```
(46.2 - 33.7) / 46.2
≈ 27.1%
```

这里一定要区分：

- CPU 占用率下降了 **12.5 个百分点**。
- CPU 占用率相对下降了 **27.1%**。

同时，优化后八路的最低编码帧率仍有约 24.95fps，每路检测频率约 10 次/秒。

说明在这一组对照中，CPU 下降的同时基本保持了原有处理吞吐。

为什么显示路径优化，编码延迟也可能下降？

因为多个模块共享 CPU 调度资源和内存带宽。显示分支减少 CPU 上传之后，其他任务可能受到更少的资源竞争。

这是合理的解释，具体贡献比例还需要独立的带宽和调度分析才能确定。

这些数据来自 [DMA 导入优化实测报告](D:/EDA/1-Linux Projects/rk3588-edgevision/docs/experiments/optimization.md)。

注意，这是八路文件压力测试的短时对照结果。这里的 p95 是从分析插件入口到编码输出的板内处理延迟，不能作为摄像头到显示器的完整画面延迟。

**这一课真正需要你记住的性能数字只有一个，相同八路负载下，系统 CPU 平均占用相对降低约 27%。**

---

# 十三、GPU 视频墙是如何实现的

前面解决了 GPU 如何读取图片的问题，接下来学习 GPU 如何将多张图片组合显示。

## 13.1 为什么单独建立视频墙管线

项目中多个摄像头各自有独立的视频处理管线。

```
USB1 管线 ──┐
            │
CSI  管线 ──┼──► GPU 视频墙管线
            │
USB2 管线 ──┘
```

每个输入通道通过 `appsink` 获取处理完成的视频帧，再交给视频墙对应的 `appsrc`。

```
摄像头管线

... ! evosd ! tee
               │
               ├── 编码推流
               │
               └── appsink
                      │
                 应用层转交
                      │
                      ▼
                    appsrc
                      │
                      ▼
                   视频墙
```

这样设计有几个好处。

- 不同摄像头可以独立管理。
- 显示逻辑与编码逻辑相对独立。
- 视频墙可以统一管理各路显示时间戳。
- 便于动态调整某一路视频的位置和大小。
- 显示队列可以独立丢弃过期帧。

其中应用层转交可以复用原来的图像内存，前面介绍的 `gst_buffer_copy()` 就是在这里使用的。

---

## 13.2 视频墙的实际管线

每一路视频对应一条输入支路。

```
appsrc
   │
 queue
   │
evdmabridge
   │
glupload
   │
capsfilter
   │
glcolorconvert
   │
   ▼
glvideomixer
```

多路输入汇合：

```
USB1 ── glupload ── glcolorconvert ──┐
                                     │
CSI  ── glupload ── glcolorconvert ──┤
                                     ├── glvideomixer
USB2 ── glupload ── glcolorconvert ──┤        │
                                     │        ▼
统计 ── glupload ── glcolorconvert ──┘   glimagesink
```

各个元素的职责如下。

|元素|职责|
|---|---|
|appsrc|接收应用层送入的视频帧|
|queue|解耦线程并限制积压|
|evdmabridge|将线性 NV12 DMA-BUF 适配为 DMA_DRM 描述|
|glupload|将图像导入 GL 资源|
|glcolorconvert|处理 GL 纹理颜色格式转换|
|glvideomixer|完成多路图像缩放、布局及合成|
|glimagesink|将最终画面渲染到显示窗口|

GPU 合成阶段使用：

```
video/x-raw(memory:GLMemory),
format=RGBA
```

使后续处理能够在 GL 资源体系内继续进行，常规显示路径无需主动把合成结果下载到 CPU。

项目开启截图功能时会额外使用 `gldownload`，这是独立的截图分支。

---

## 13.3 glvideomixer 如何控制布局

这是项目中管线构建的真实逻辑。

```
s << "glvideomixer name=mix background=black ";
```

然后给每个输入 Pad 设置位置及尺寸。

```
sink_0::xpos=0
sink_0::ypos=0
sink_0::width=960
sink_0::height=540
```

第二路：

```
sink_1::xpos=960
sink_1::ypos=0
sink_1::width=960
sink_1::height=540
```

以此类推。

对于 1920×1080 的输出：

```
(0,0)                (960,0)
   ┌───────────────────┬───────────────────┐
   │                   │                   │
   │      sink_0       │      sink_1       │
   │                   │                   │
   ├───────────────────┼───────────────────┤
   │                   │                   │
   │      sink_2       │      sink_3       │
   │                   │                   │
   └───────────────────┴───────────────────┘
(0,540)              (960,540)
```

对不同输入设置：

```
sizing-policy=keep-aspect-ratio
```

可以让对应画面在指定区域内尽量保持原始比例。

项目还可以在运行过程中动态修改这些 Pad 属性，包括：

```
xpos
ypos
width
height
alpha
```

例如选中一路摄像头全屏显示时，扩大该路显示区域，同时隐藏其他输入。

整个过程中，其他摄像头仍然可以继续采集、推理、编码。

无需重新启动整条管线。

---

# 十四、MIPI 与 HDMI 双屏是如何实现的

这一部分你应该印象很深，因为之前我们进行了多次实际联调。

## 14.1 先理解 Linux 图形显示架构

在我们的 Buildroot 系统中，可以把显示流程简化成以下层次。

```
应用层
┌───────────────────────────────┐
│ Qt 控制台     GStreamer 视频墙 │
└───────────────┬───────────────┘
                │
             Wayland
                │
                ▼
              Weston
                │
                ▼
            DRM / KMS
                │
                ▼
           RK3588 VOP2
            ┌───┴───┐
            ▼       ▼
          MIPI     HDMI
```

其中：

### Qt

负责创建控制窗口、绘制界面和处理触摸事件。

### Wayland

定义应用程序与显示合成器之间的通信协议。

### Weston

我们的系统实际运行的 Wayland 合成器，负责窗口显示、输出管理和合成等工作。

### DRM/KMS

Linux 内核中的图形显示与模式设置子系统。

负责管理显示设备、显示模式、显示平面等资源。

### VOP2

RK3588 的显示处理硬件，参与最终显示输出。

要区分清楚，GPU 负责渲染合成图像，显示控制硬件负责将最终画面按显示时序输出到屏幕。

---

## 14.2 为什么刚开始两块屏幕只能显示相同内容

还记得刚连接 HDMI 时，你观察到的现象吗？

> 已可以正常显示，与板端画面一致。

当时系统使用的是镜像输出。

```
        同一桌面内容
          ┌──┴──┐
          ▼     ▼
        MIPI   HDMI
```

这种情况下，我们无法让小屏单独显示控制台，同时让大屏显示视频墙。

因此在双屏实验期间，我们临时调整了 Weston 的厂商扩展配置。

```
WESTON_OUTPUT_MIRROR=none
WESTON_OUTPUT_FLOW=horizontal
```

将两块屏幕配置为水平扩展桌面。

实测得到的逻辑坐标为：

```
DSI-1 原点：      (0, 0)
HDMI-A-1 原点：   (1080, 0)
```

可以理解成一块更大的虚拟桌面。

```
(0,0)       (1080,0)
  ┌──────────┬─────────────────────────┐
  │          │                         │
  │          │                         │
  │   MIPI   │          HDMI           │
  │          │       1920 × 1080       │
  │ 1080     │                         │
  │   ×      ├─────────────────────────┘
  │ 1920     │
  │          │
  └──────────┘
```

虽然你的显示器是 2K 显示器，项目这轮实际使用的 HDMI 输出模式为 1920×1080。

---

## 14.3 如何让 Qt 知道哪块屏幕是 HDMI

在 [src/display.cpp](D:/EDA/1-Linux Projects/rk3588-edgevision/src/display.cpp) 中，程序会枚举 Qt 的屏幕对象。

```
QScreen *hdmi = nullptr;
QScreen *dsi = nullptr;
```

根据屏幕名称、尺寸和位置找到正确的输出设备。

然后创建两个窗口。

```
show(panel, dsi, "EdgeVision MIPI");

show(video, hdmi, "EdgeVision HDMI");
```

其中：

```
panel → MIPI 控制台
video → HDMI 视频墙窗口
```

核心设置包括：

```
w.setFlags(
    Qt::Window |
    Qt::FramelessWindowHint
);

w.setScreen(out);

w.setGeometry(out->geometry());

w.show();
```

此处使用了无边框窗口，并对窗口映射后的实际位置进行额外检查。

这是因为我们之前遇到了一个真实的双屏显示故障。

---

## 14.4 为什么当时 HDMI 只能显示左半边

你当时反馈的是：

> HDMI只显示了左半，右半为板端原始桌面。

这个现象非常适合作为显示系统的排查案例。

首先，可能会怀疑 GPU 合成布局出了问题。

但我们检查 GPU 合成后的截图，发现图片是完整的。

```
GPU 合成结果：正常

┌───────────┬───────────┐
│    A      │     B     │
├───────────┼───────────┤
│    C      │     D     │
└───────────┴───────────┘
```

最终 HDMI 实际显示却是：

```
┌───────────┬───────────┐
│           │           │
│   视频    │   桌面    │
│           │           │
└───────────┴───────────┘
```

进一步通过 Wayland 调试日志发现，窗口最初收到：

```
1920 × 1080
```

随后又被重新配置为：

```
1080 × 1920
```

也就是 MIPI 主屏幕的尺寸。

我们又通过 `kmsgrab` 检查实际 HDMI 的 CRTC 输出，验证最终屏幕上只有左侧约 840 像素显示视频。

最终定位到这套 BSP 的 Qt/Weston 全屏窗口分配行为。

请求全屏后，窗口在后续配置过程中可能重新被分配到主输出对应的几何区域。

最后采用的解决方案包括：

- 使用普通无边框窗口；
- 明确设置目标屏幕；
- 设置对应的扩展桌面逻辑坐标；
- 窗口映射后再次定位；
- 校验窗口最终所属屏幕和实际尺寸。

这套方案在当前厂商 Qt/Weston 环境中验证通过，其他标准 Wayland 环境未必允许应用自由控制窗口坐标。

这个案例最重要的价值是学会分层排查。

```
原始视频是否正常？
        ↓
GPU 合成结果是否正常？
        ↓
Wayland 窗口尺寸是否正常？
        ↓
KMS 实际显示输出是否正常？
        ↓
物理屏幕显示是否正常？
```

仅仅看到 GPU 每秒合成了 25 帧，无法证明最终用户看到的画面是正确的。

---

## 14.5 GStreamer 如何把视频画到 Qt 创建的窗口中

Qt 负责创建窗口。

GStreamer 的 `glimagesink` 负责显示视频。

那么两者如何关联起来？

答案是 `GstVideoOverlay`。

项目首先获取 Qt 使用的 Wayland 连接与窗口对应的 Surface。

```
auto native = app.platformNativeInterface();

auto wl = static_cast<wl_display *>(
    native->nativeResourceForIntegration("display")
);

auto surface =
    native->nativeResourceForWindow("surface", &video);
```

接着将已有 Wayland Display 提供给 GStreamer GL。

```
auto display =
    gst_gl_display_wayland_new_with_display(wl);
```

最后，将 HDMI 窗口的 Surface 交给视频输出元素。

```
gst_video_overlay_set_window_handle(
    GST_VIDEO_OVERLAY(sink),
    reinterpret_cast<guintptr>(surface)
);
```

以及指定绘制区域：

```
gst_video_overlay_set_render_rectangle(
    GST_VIDEO_OVERLAY(sink),
    0,
    0,
    1920,
    1080
);
```

这样，GStreamer 就可以使用 Qt 已经创建好的 HDMI 窗口来显示视频。

```
              Qt
               │
       创建 Wayland 窗口
               │
               ▼
          wl_surface
               ▲
               │
       GstVideoOverlay
               │
               ▼
          glimagesink
               ▲
               │
          GPU 视频墙
```

这也是为什么程序退出时需要注意销毁顺序。

必须保证视频管线使用窗口期间，相应的 Qt 窗口及 Wayland 资源仍然有效。

---

## 14.6 小屏触摸为什么可以控制大屏

我们在 MIPI 上运行的是 Qt 控制台。

触摸事件经过 Qt 处理后，更新应用中的布局状态。

```
selected = i;
```

或者：

```
mode = i;
```

随后调用：

```
layout();
draw();
```

对应逻辑为：

```
用户触摸 MIPI
       │
       ▼
Qt 接收触摸事件
       │
       ▼
修改选中通道 / 显示模式
       │
       ▼
修改 glvideomixer 输入 Pad 属性
       │
       ▼
HDMI 视频墙实时改变
```

我们实际实现和联调过的三种布局包括：

- **主辅模式**：一路主画面、两路缩略图及统计。
- **四格模式**：三路视频加一格统计信息。
- **全屏模式**：显示选中的单路视频。

控制操作主要改变显示参数，不需要重新创建摄像头、解码器、NPU 或编码器管线。

这就是双屏控制的完整原理。

---

# 十五、重新认识整个项目的数据流

到第八课结束，我们已经能够从底层内存的角度重新理解整个系统。

```
USB 摄像头 / CSI 摄像头 / 文件 / RTSP
                    │
                    ▼
             视频采集与解码
               V4L2 / MPP
                    │
                    ▼
             原始视频缓冲区 A
                    │
               evinfer
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       │
     RGA 预处理                 │
        │                       │
        ▼                       │
    RGB 缓冲区 B                │
        │                       │
        ▼                       │
     RKNN 推理                  │
        │                       │
        ▼                       │
   CPU 后处理 / NMS             │
        │                       │
        ▼                       ▼
    最新检测结果 ───────────► evosd
                                │
                            RGA 画框
                                │
                                ▼
                       NV12 DMA-BUF C
                                │
                               tee
                                │
                    ┌───────────┴──────────┐
                    │                      │
                    ▼                      ▼
               evdmabridge            MPP 硬件编码
                    │                      │
                    ▼                      ▼
                 EGLImage                H.264
                    │                      │
                    ▼                      ▼
              External OES               RTSP
                    │                      │
                    ▼                      ▼
               Mali GPU                 电脑
                    │
                    ▼
              glvideomixer ◄──── Qt 触控控制
                    │                   │
                    ▼                   ▼
                 HDMI                  MIPI
```

现在再回头看我们最开始的项目目标，RK3588 的各类主要多媒体硬件都已经有了明确分工。

|硬件或技术|项目职责|所属课程|
|---|---|---|
|V4L2、USB、ISP|视频采集|第三课|
|MPP|硬件编解码|第三、四课|
|RTSP|视频网络发布|第四课|
|RGA|图像预处理与检测框绘制|第五课|
|NPU、RKNN|YOLOv8n 目标检测|第六课|
|CPU、多线程|异步推理调度|第七课|
|DMA-BUF|硬件间缓冲区共享|第八课|
|Mali GPU|多路视频合成|第八课|
|Qt、Wayland|双屏显示与控制|第八课|

---

# 十六、本课的面试重点

以下直接给出可以用于面试的回答稿，暂时不要求你回答。

## 问题一：你们项目是怎么实现零拷贝的？

> 我们主要通过 Linux DMA-BUF 机制实现多媒体硬件之间的缓冲区共享。比如 MPP 解码后的图像可以通过 fd 导入 RGA，RGA 处理后的 NV12 缓冲区封装成 GstMemory，再由编码和显示分支共享。
> 
> 在 GPU 显示部分，我还适配了 GStreamer 的 DMA_DRM 格式描述，并通过 EGL 外部纹理导入，让 GPU 直接采样 DMA-BUF 中的图像，减少 CPU 映射和纹理上传。
> 
> 目前实现的是关键路径上的零拷贝，RGA 预处理和 OSD 仍然需要生成输出图像，默认 RKNN 输入路径也仍有数据复制。

---

## 问题二：DMA-BUF 为什么能够实现不同硬件之间的共享？

> DMA-BUF 是 Linux 内核提供的跨驱动共享缓冲区机制。用户态通过文件描述符引用底层缓冲区，其他设备驱动可以导入这个缓冲区，并建立适合自己的 DMA 地址映射。
> 
> 因此不同硬件可以访问同一组底层内存，不需要应用程序在每个模块之间重新复制整张图片。同时还要处理缓冲区生命周期、缓存一致性和硬件任务同步问题。

---

## 问题三：既然使用了 DMA-BUF，为什么还要自己写插件？

> 我们使用的 Rockchip 多媒体插件与新版 GStreamer GL 插件之间存在格式描述兼容问题。上游虽然提供了 DMA-BUF 类型的 NV12 图像，但下游需要 DMA_DRM 格式及相应的内存特征。
> 
> 因此我基于 GstBaseTransform 实现了 evdmabridge 插件，在确认底层确实是线性 NV12 DMA-BUF，并检查平面、步长、偏移和缓冲区范围后，转换 Caps 描述，同时保留原始 GstMemory。

---

## 问题四：你是如何发现 GPU 显示性能问题的？

> 最初视频能够正常显示，但多路运行时 CPU 占用仍然偏高。我开启 GStreamer GL 调试日志后发现，glupload 实际采用了 Raw Data 上传路径。
> 
> 随后我编写 EGL 能力探测程序，发现当前 Mali 驱动对于线性 NV12 的导入标记为 external_only，因此调整了管线协商时机，并指定 external-oes 外部纹理。
> 
> 优化后通过 GL 跟踪确认使用了 DirectDmabufExternal 路径，在相同八路视频负载的短时对照测试下，系统 CPU 平均占用从 46.2% 降至 33.7%，相对降低约 27%。

**这道题是本课最值得掌握的一道题。**

它完整体现了你发现问题、分析底层原因、修改程序及验证性能的过程。

---

## 问题五：怎么保证 GPU 还没读取完，缓冲区不会被下一帧覆盖？

> 我们通过 GstMemory 的引用计数以及自定义缓冲池所有权管理来保证生命周期。具体做法是将持有 DMA 缓冲区的 shared_ptr 绑定在 GstMemory 的 qdata 上，只有对应 GstMemory 最终释放后，才释放这部分所有权，允许缓冲池重新使用相应槽位。
> 
> 同时还需要保证硬件任务的完成顺序。例如当前 RGA 采用同步调用，完成后才将结果交给下游。

---

## 问题六：双屏显示是如何实现的？

> 我们在 Buildroot 的 Weston 环境下将 MIPI 和 HDMI 配置为扩展输出，通过 Qt 枚举屏幕并分别创建控制窗口和视频窗口。然后获取 HDMI 窗口对应的 Wayland Surface，通过 GstVideoOverlay 交给 glimagesink 显示视频墙。
> 
> MIPI 上的触摸操作会动态修改 glvideomixer 各输入 Pad 的位置、尺寸和透明度，实现主辅、四格和全屏切换，后台摄像头采集、分析和编码可以继续运行。

---

# 十七、本课需要掌握到什么程度

考虑到你只有三天准备时间，我把优先级划分如下。

### 第一优先级：必须能够独立解释

- DMA 和 DMA-BUF 的区别。
- fd 为什么可以用于共享图像。
- 为什么 OSD 需要独立输出缓冲区。
- 为什么 DMA-BUF 不代表已经实现零拷贝。
- `evdmabridge` 的实际作用。
- GPU 外部纹理优化的排查过程。
- CPU 相对下降约 27% 的实验依据。
- 双屏显示及触摸控制的整体实现。

### 第二优先级：面试追问时能够解释

- MMU 和 IOMMU。
- CMA 和 DMA Heap。
- CPU Cache 一致性。
- Stride、Offset 和 Modifier。
- `GstBuffer` 与 `GstMemory` 的生命周期。
- EGLImage 和 External OES。
- Wayland、Weston、DRM/KMS 之间的关系。

### 第三优先级：时间充裕时再深入

- DMA-BUF 内核驱动的 attach、map 和 unmap 实现。
- dma-fence 和显式同步机制。
- EGL 扩展完整调用流程。
- OpenGL ES Shader 编写。
- DRM Atomic KMS 和 VOP2 驱动内部实现。

不需要为了准备简历，把自己先训练成一个 Linux 图形驱动工程师。

---

# 第二天结束

到这里，我们已经学完了整个项目的主要业务功能和硬件加速链路。

第一天解决的是视频如何采集、解码、处理和传输。

第二天解决的是 RK3588 的各种异构硬件如何协同工作，以及我们自己编写了哪些核心模块。

第三天将集中处理面试中最容易拉开差距的内容。

|课程|内容|
|---|---|
|第九课|多线程、生产者消费者、锁、队列、背压与低延迟设计|
|第十课|性能分析、延迟测量、资源监控及容量测试|
|第十一课|八轮长测故障复盘，GDB、Valgrind、内核 Panic、双解码核竞争与错峰调度|
|第十二课|简历逐句拆解、项目完整讲述及面试追问|

其中，第十一课会重点讲我们实际遇到的几次系统卡死，以及为什么最后采用错峰提交方案，包括哪些问题已经定位，哪些仍然只有实验依据、尚未确定根因。

这些真实的排查经历，是这个项目区别于普通 RK3588 模型部署 Demo 的重要价值。