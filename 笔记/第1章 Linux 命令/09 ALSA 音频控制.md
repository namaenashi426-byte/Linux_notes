## aplay：播放音频

- **说明**：Linux 的 ALSA（Advanced Linux Sound Architecture）音频架构自带的命令行播放工具。
- **语法**：`aplay [选项] [音频文件]`
- **支持格式**：wav、au、ayff、raw
- **选项**
	- `-l`：列出所有音频设备（声卡号 + 设备号）。
	- `-L`：列出系统的 ALSA PCM 设备，名称可用于指定 aplay 播放设备。
	- `-D`：指定播放设备，可选指定方式如下：
		- `hw:i,j`，隐式名称，`i` 是声卡号、`j` 是设备号。
		- `plughw:i,j`，会使用插件进行采样率转换、采样格式转换和通道数转换，以匹配ALSA原生支持的音频参数。==🔴没法解决“编码格式不匹配”的问题==
			- `aplay --dump-hw-params -D hw:0,0 /dev/zero`：打开指定的声卡 PCM 设备，读出它“原生支持”的硬件参数范围，然后退出，并不真正播放声音。
		- ALSA PCM 名称，如 `deaulat`、`sysdefault` 等。
	- `-t`：指定文件类型（voc、wav、raw、au），省略则按 wav 处理。
	- `-d`：播放指定秒数后停止。
	- `-q`：静默模式，不输出播放状态等提示。
	- `-v`：显示详细的播放信息。

## alsamixer：调节音量

- **说明**：ALSA 的交互式终端图形界面，用来调整播放音量等混音器设置。
- **操作**
	- 方向键：调节。
	- `M` 键：开 / 关静音。
- **显示**
	- 条柱是 dB 映射的百分比（与原始硬件百分比不同，更贴近人耳感知）。
	- 开关项显示 `MM`（静音）或 `00`（开启）。
- **关键调节项**
	- `Headphone`：耳机。
	- `Speaker`：扬声器。
	- `Playback`：总播放音量（DAC 数字音量）。
	- `Left Output Mixer PCM`：左声道音量。
	- `Right Output Mixer PCM`：右声道音量。

> [!note] 注
> PCM 指脉冲编码调制，这里可视为 DAC 通路的输出阀门。

## alsactl：保存 / 恢复声卡状态

- **说明**：ALSA 的控制命令，用来存取声卡驱动状态。
- **`alsactl store`**：把当前状态保存到配置文件，**关机前**用。
- **`alsactl restore`**：从配置文件加载状态，**开机时**用。
> [!note] 注
> 声音配置文件位于 `/var/lib/alsa/asound.state`。

## PulseAudio：声音服务器

- **说明**：==PulseAudio 是位于应用程序和 ALSA 之间的声音服务器==，负责混音、路由、切换设备和音量，再把音频交给 ALSA 声卡。
```text
应用程序 → PulseAudio → ALSA → 声卡
```
- **启动模式**
	- **system 模式**：使用 `--system` 参数启动服务，PulseAudio 将作为系统服务运行，多个用户共用同一个声音服务。
	- **user 模式**：每个登录用户可以启动属于自己的 PulseAudio 服务（不带 `--system` 参数）。
- **声音对象**
	- `source`：音频输入端点，接收麦克风、蓝牙麦克风等设备的音频输入。
	- `source-output`：服务从某一输入端点读出的音频流。
	- `sink`：音频输出端点，将音频输出到扬声器、耳机、蓝牙音箱等播放设备。
	- `sink-input`：服务写入某一输出端点的音频流。
	- `card`：声卡设备，如 ALSA 声卡或 BlueZ 蓝牙设备。
	- `profile`：card 工作模式，如模拟立体声、A2DP、HSP/HFP等。
	- `module`：PulseAudio 的功能模块。
- **常用模块**
	- `module-udev-detect`：检测 ALSA 声卡。
	- `module-alsa-card`：为声卡创建 card、sink 和 source。
	- `module-bluez5-discover`：通过 BlueZ 发现蓝牙音频设备，并加载 `module-bluez5-device`。
	- `module-bluez5-device`：创建 `bluez_card`，提供 A2DP、HSP/HFP 等 profile。
	- `module-bluetooth-policy`：根据蓝牙 profile 自动加载 `module-loopback`。
	- `module-loopback`：把一路 source 的 PCM 复制到另一路 sink，常用于把输入设备路由到扬声器。
>[!note] 注
>`PulseAudio` 服务位于 `/usr/bin/pulseaudio`，服务自启动脚本一般位于 `/etc/init.d/S50pulseaudio`。

## pactl：声音管理器

- **说明**：==PulseAudio 服务的命令行客户端==，用于查看声音对象、切换设备和 profile、调整音量以及加载模块。
- **语法**：`pactl [选项] <command> [参数]`
- **可选命令**
	- `info`：查看 PulseAudio 服务信息。
	- `list`：列出全部 PulseAudio 声音对象。
	- `set-default-sink` / `set-default-source`：设置默认输出 / 输入设备。
	- `set-sink-volume` / `set-sink-mute`：调整输出音量 / 静音。
	- `set-card-profile`：切换 card 的工作模式。
	- `load-module` / `unload-module`：加载 / 卸载模块。
- **全局选项**
	- `-s <socket>`：指定 PulseAudio socket。
		- 适用于 pactl 找不到服务实际运行路径的情形；
		- 也可在服务启动脚本中直接指定环境变量 PULSE_RUNTIME_PATH，一般运行于 `/run/pulse`。
- **常用命令**
```bash
1、查看服务和对象
pactl info                              # 服务信息、默认 sink/source
pactl list                              # 列出全部 PulseAudio 声音对象。
pactl list sinks                        # 列出输出设备-详情
pactl list short sinks                  # 列出输出设备-概要
pactl list short sources                # 列出输入设备-概要
pactl list short cards                  # 列出声卡-概要
pactl list short modules                # 列出已加载模块-概要
pactl list short source-outputs         # 列出从 source 读取的音频流-概要
pactl list short sink-inputs            # 列出写入 sink 的音频流-概要

2、设置默认设备
pactl set-default-sink <设备名>
pactl set-default-source <设备名>

3、音量调整
pactl set-sink-volume <设备名> 30%    # 修改的是当前 port 的音量，可通过输出设备详情查看
pactl set-sink-port <设备名> <端口名>  # 端口指耳机/扬声器
pactl set-sink-mute <设备名> toggle   # 静音切换

4、切换 card profile
pactl set-card-profile <card名> <可用profile>  # 可用 profile 可通过声卡详情查看

5、加载和卸载模块
pactl load-module <模块名>
pactl unload-module <模块编号>
```
