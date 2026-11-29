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
- **`alsactl store`**：把当前状态保存到配置文件（默认 `/var/lib/alsa/asound.state`），**关机前**用。
- **`alsactl restore`**：从配置文件加载状态，**开机时**用。
