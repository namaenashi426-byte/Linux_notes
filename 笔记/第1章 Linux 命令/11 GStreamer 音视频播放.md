## gst-discoverer-1.0：查看音视频信息

- **说明**：GStreamer 的媒体分析工具，只读取文件信息，不播放。
- **语法**：`gst-discoverer-1.0 [-v] <文件>`
- **选项**
	- `-v`：显示详细拓扑、编码、分辨率、帧率、码率和音频参数。
	- `-t <秒>`：设置分析超时。
- **示例**

```bash
gst-discoverer-1.0 video.mp4    # 查看容器、视频/音频编码、分辨率、帧率
```

## gst-typefind-1.0：快速识别文件类型

- **说明**：只判断文件类型，不解析完整媒体参数。
- **语法**：`gst-typefind-1.0 <文件>`
- **示例**

```bash
gst-typefind-1.0 video.mp4    # 例如输出 video/quicktime, variant=iso
```

## gst-inspect-1.0：查看 GStreamer 元素及详细属性

- **说明**：查看 GStreamer 元素、输入输出 Caps 和其他属性。
- **语法**
	- `gst-inspect-1.0`：列出所有元素。
	- `gst-inspect-1.0 <元素>`：查看指定元素。
- **用法示例**

```bash
gst-inspect-1.0 | grep -i h264         # 查找 H.264 相关元素
gst-inspect-1.0 playbin | grep "sink"  # 查看 playbin 的 sink 相关属性
gst-inspect-1.0 avdec_h264             # 查看 H.264 解码器详情
```

- **关键信息解读**

```text
注1：GStreamer 中的元素通过 Pad 与外界交换数据
注2：各元素 Pad 通过 Caps 进行数据协商
......
Pad Templates:                       # Pad：描述该元素能够接受/产生什么样的数据
  SINK/SRC template: 'sink' / 'src'    # sink 为输入Pad，src 为输出Pad
  Availability: Always / Sometimes     # Pad 可用性：持久存在/动态创建
  Capabilities:                        # Caps：具体能力描述 
	  video/x-raw                        # 如接受原始视频输入
		  format: ...                      # 对视频的格式要求
		   width: ...                      # 对视频的宽度要求
		  height: ...                      # 对视频的高度要求
	   framerate: ...                      # 对视频的帧率要求
	  ......
......
Element Properties:                  # 描述可配置的元素属性
  location                             # 如 filesrc 的 location 属性
  ...
......
```
- **常用元素**
	**1. SRC 元素（源点）** 
	- `filesrc`：读取本地文件，`location=` 指定文件路径如 `/media/video.mp4`。
	- `v4l2src`：从摄像头采集视频，`device=` 指定设备节点如 `/dev/video0`。
	- `alsasrc`：从音频硬件采集声音。
	- `souphttpsrc`：通过HTTP协议拉取网络流，`location=` 指定URL。
	- `videotestsrc`：生成测试图。
	- `audiotestsrc`：生成测试音。
	**2. SINK 元素（终点）** 
	- `filesink`：将数据写入文件，`location=` 指定文件路径如 `/media/video.mp4`。==🟡一般配合`gst-launch-1.0 -e` 确保封装器在退出时能写完文件尾，实现安全写文件==。
	- `fakesink`：丢弃数据，不出画面/音频。
	- `fakevideosink`：同 `fakesink`，但更符合真实视频sink场景，适合进行视频处理性能/吞吐量测试。
	- `autovideosink`：自动选择可用的视频播放设备。
		- ==🔴注意==，其是根据元素内部的Rank进行挑选的，只会检查是否真的是个视频播放设备，而不管该设备的播放环境是否真的就绪。所以，多数情况下仍需显式指定`sink`。
	- `autoaudiosink`：自动选择可用的音频播放设备。
		- 它与 `autovideosink` 具有相同的特性，但它有“回退”机制：顺序尝试所有候选，直到有一个被成功打开；回退链的末尾是`fakesink`。
	- `fbdevsink`：直接使用帧缓冲设备，`device=`指定帧缓冲设备如 `/dev/fb0`。
		- ==🟢最为底层，且由于是直接操作帧缓冲，通常效率、性能较差==。
		- ==🔴只接受 RGB 颜色空间==，一般需要在前管道用 `videoconvert` 做颜色空间转换。
	- `waylandsink`：使用 Wayland 合成器（通常为 Weston 显示服务器），`display=`指定Wayland显示名称如 `wayland-1`。
		- ==🟢是运行 Wayland 桌面、需要窗口化播放或与其他 UI 元素共存时的标准选择==。
	- `kmssink`：通过 DRM/KMS（直接渲染管理器 / 内核模式设置）框架直接操作显示控制器和硬件图层（Plane）。
		- ==🟢直接走内核显示驱动，是嵌入式无桌面环境下的标准选择==；
		- ==🔴通常与 Weston 服务互斥，二者同时运行会争抢 DRM 设备==。
	- `alsasink`：使用 ALSA 音频播放设备，`device=`指定 ALSA PCM 名称如 `default、hw:0,0` 等。
	**3. 中间元素
	- `qtdemux`：解复用，拆解 MP4 容器，分出视频流和音频流。
	- `h264parse`：解析 H.264 码流，并补全 Caps 信息。
	- `avdec_h264`：基于 FFmprg 的 H.264 解码器。
	- `videoconvert`：**转换视频颜色空间**。
	- `audioconvert`：**转换音频采样格式**。
	- `capsfilter`：Caps过滤器，一般直接写 `CapsFilter` 字符串即可。`CapsFilter` 字符串示例如下：
		- `video/x-raw,width=640,height=480,framerate=30/1`。
	**4. “一键式”元素
	- `playbin`：
		- **“一键式播放”**，一般只需设置 `uri=` 属性，就能自动处理从源选择到最终显示的所有环节。
		- **URI 示例**：
			- 本地文件：`uri=file:///meadia/video.mp4`；==🔴注意==，前缀 `file://` 不可省略，且必须使用绝对路径 `/meadia/video.mp4`。
			- 网络流：`uri=http://...`
		- `video-sink=`：显示指定视频 `sink`。
		- `audio-sink=`：显示指定音频 `sink`。
	- `uridecodebin`：
		- **“万能”SRC元素**，只需指定一个任意 `uri=`如本地文件、HTTP等，就可以自动完成“源选择 → 解复用 → 解码“全链路，输出裸媒体流，可直接接入`sink`完成最终的音视频输出。
		- 同时是 `playbin` 的核心环节。
	- `decodebin`：
		- **“万能”解码器（中间元素）**。自动完成“解复用 → 解码”链路。
		- 同时是 `uridecodebin` 的核心环节。

## gst-launch-1.0：搭建并运行管线

- **说明**：快速构建、运行和测试多媒体处理管道，是一个实用的开发和调试工具。
	- **管道**：
		- 一个管道由一系列元素构成。
		- 元素之间用感叹号 **`!`** 连接，表示数据从上一个元素流向下一个元素。 
	- **Caps 过滤器**：GStreamer 中非常重要的概念。
		- 用于定义元素之间流动的数据格式，如视频的分辨率、帧率、编码格式等。
		- 可以在管道中直接插入一个 `CapsFilter` 字符串来手动约束和介入上下游管道间数据协商。
		- ==🔴注意==，实际数据输出能力仍取决于上游元素，若上游本身不支持 `CapsFilter` 所指定的数据格式，协商会失败，管道会报错并停止。
- **语法**：`gst-launch-1.0 [选项] 元素 [属性=值] ! 元素 ...`
- **选项**
	- `-v`：输出详细的状态信息、属性变化和 Caps 协商过程，是调试管道的首选。
	- `-q`：静默模式，不打印进度信息。
	- `-e`：收到中断停止时向管道发送 EOS（流结束）信号，让管线正常收尾。

- **示例**
```shell
gst-launch-1.0 videotestsrc ! fbdevsink    # framebuffer 显示测试图
gst-launch-1.0 filesrc location=video.mp4 ! decodebin ! videoconvert ! fbdevsink  # 手动搭建并运行管线（未做音频流分支）
gst-launch-1.0 uri=file:///meadia/video.mp4 video-sink=fbdevsink # 自动搭建并运行管线
```

## gst-play-1.0：简易播放器

- **说明**：基于 `playbin` 的简易播放器，并实现了基础按键交互。
	- ==🔴不要在后台播放==！会卡住终端。
- **语法**：`gst-play-1.0 [选项] <文件/文件夹>`
- **选项**
	- `--videosink=<元素>`：指定视频输出端。
	- `--audiosink=<元素>`：指定音频输出端。
	- `--no-interactive`：禁用键盘交互，适合于脚本测试。
	- `-q`：静默模式。
- **快捷键**
	- k：查看快捷键。
	- 方向键：±音量、±进度。
	- 空格键：暂停/继续。
	- b：播放上个文件。
	- n：播放下个文件。
	- +：播放加速。
	- - ：播放减速。
	- d：（视频）播放反转。
- **示例**

```bash
gst-play-1.0 . --videosink=fbdevsink --audiosink=alsasink  # 播放当前目录下的音视频文件
```

