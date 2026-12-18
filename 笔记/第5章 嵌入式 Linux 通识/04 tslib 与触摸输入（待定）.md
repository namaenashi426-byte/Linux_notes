## 库文件（tslib.h）

- **说明**：`<tslib.h>` 提供 tslib 的设备句柄、样本结构体、配置接口和读取接口；链接选项 `-lts` 表示链接 `libts`。
- **设备接口**：Linux 上通常通过 `/dev/input/eventN` 接收驱动上报的触摸事件；input 事件结构体见 [[0-1-1 Input 子系统]]。
- **基本对象**：
	- `struct tsdev *`：设备句柄，关联已打开的设备及其处理模块。
	- `struct ts_sample`：一个单点样本。
	- `struct ts_sample_mt`：带有触点身份信息的多点样本条目；`mt` 是 multi-touch（多点触摸）的缩写。

## tslib 与模块链（待定）

- **说明**：tslib 是用户空间的触摸输入处理库，将设备事件转换为统一的样本，并提供单点、多点两组读取接口。
- **模块分工**：
	- **输入模块**：从设备取得事件并解析为 tslib 样本，例如 Linux input 设备对应的 `input` 模块。
	- **滤波模块**：对样本进行处理，例如 `dejitter` 抑制小幅坐标抖动，`pthres` 按压力阈值过滤样本。
	- **坐标校准模块**：`linear` 根据校准参数，将设备坐标转换为目标坐标。
- **处理顺序**：设备 → 输入模块 → 按配置排列的处理模块 → 应用程序。某模块的输出作为下一模块的输入，整体称为模块链。
- **读取入口**：
	- **处理后读取**：经过配置的模块链，得到滤波、校准等处理后的样本。
	- **原始读取（raw）**：从输入模块取得已经解析好的 tslib 样本，绕过后续处理模块。
- **接口组合**：

| 数据组织 | 经过模块链处理 | 从输入模块直接读取 |
|---|---|---|
| 单点样本 | `ts_read` | `ts_read_raw` |
| 多点帧 | `ts_read_mt` | `ts_read_raw_mt` |

- **多点处理**：多点读取沿模块链调用各模块的多点处理函数；模块按配置顺序处理帧中的触点记录。

## 模块配置与坐标校准（待定：校准文件没找到）

- **说明**：模块配置决定数据经过哪些处理；坐标校准参数决定设备坐标怎样转换为目标坐标。
- **模块配置文件**：
	- 通常为 `/etc/ts.conf`，环境变量 `TSLIB_CONFFILE` 可以指定其他路径。
	- `module_raw 模块名 [参数]`：加载原始输入模块。
	- `module 模块名 [参数]`：加载后续处理模块；配置中的先后顺序决定样本处理顺序。
- **最小配置示例**：下面是配置文件内容，使用 Linux input 输入模块，再进行线性坐标校准。

```text
module_raw input
module linear
```

- **坐标变换**：
	- 设备坐标使用输入设备自己的坐标范围；目标坐标通常对应显示区域的像素位置。
	- `linear` 使用线性组合与偏移，把原始 `x/y` 映射为目标 `x/y`，可表达缩放、平移、轴交换等关系。
	- `ts_read` 与 `ts_read_mt` 输出模块链处理后的坐标；在上面的配置中，`linear` 负责将设备坐标转换为目标坐标。
- **校准数据文件**：
	- 通常为 `/etc/pointercal`，保存坐标变换参数；环境变量 `TSLIB_CALIBFILE` 可以指定其他路径。
	- `ts_calibrate` 是交互式校准工具，根据显示的目标位置与用户点击的设备坐标计算参数，再写入校准数据文件。
	- 模块配置由 `ts_config` 加载；`linear` 初始化时读取校准数据。更新参数后，重新初始化模块链即可使用新的变换。
- **参考**：[tslib 配置文件说明](https://github.com/libts/tslib/blob/1.21/doc/ts.conf.5)、[校准工具说明](https://github.com/libts/tslib/blob/1.21/doc/ts_calibrate.1)。

## 单点与多点的数据组织

- **说明**：单点接口提供一串点的位置序列；多点接口按帧组织多个触点的数据。
- **单点样本**：某次采样的一组坐标、接触状态和时间。连续读取多个单点样本，得到的是时间上的序列。
- **多点帧（frame）**：同一轮输入更新所对应的一组槽位记录。帧数描述时间上的批次，槽位数描述每帧容纳触点记录的能力。
- **槽位（slot）**：
	- 保存一个触点状态的位置，用编号区分。
	- 同一触点可以连续占用一个槽位；触点离开后，槽位可以被其他触点复用。
- **触点标识（tracking ID）**：
	- 区分一次持续接触的身份；同一接触的坐标变化时，身份保持不变。
	- Type B 协议以非负 ID 表示有效触点，以 `-1` 表示该槽位的触点结束；Type B 指内核按槽位保存触点状态的多点协议。
- **参考**：[Linux 多点触摸协议](https://docs.kernel.org/input/multi-touch-protocol.html)。

## ts_sample 结构体

- **说明**：单点读取接口使用的样本结构体，定义于 `<tslib.h>`。
- **成员**：
	- **`int x`**：横坐标。
	- **`int y`**：纵坐标。
	- **`unsigned int pressure`**：压力或由输入模块提供的接触状态值；传统单点应用通常以非零表示按下、`0` 表示释放。
	- **`struct timeval tv`**：样本时间；`tv_sec` 为秒部分，`tv_usec` 为微秒部分，类型来自 `<sys/time.h>`。

## ts_sample_mt 结构体

- **说明**：多点读取接口使用的槽位样本结构体，定义于 `<tslib.h>`；以下成员依据 tslib 1.21。
- **坐标与接触信息**：
	- **`int x`**：接触区域中心的横坐标。
	- **`int y`**：接触区域中心的纵坐标。
	- **`unsigned int pressure`**：该触点的压力或接触强度信息。
	- **`int slot`**：槽位编号。
	- **`int tracking_id`**：触点标识，用于关联同一次接触的连续记录。
	- **`struct timeval tv`**：该记录的时间。
- **工具与几何属性**：
	- **`int tool_type`**：产生接触的工具类型，例如手指或笔。
	- **`int tool_x`**：工具区域中心的横坐标。
	- **`int tool_y`**：工具区域中心的纵坐标。
	- **`unsigned int touch_major`**：接触椭圆的长轴长度。
	- **`unsigned int touch_minor`**：接触椭圆的短轴长度。
	- **`unsigned int width_major`**：工具区域椭圆的长轴长度。
	- **`unsigned int width_minor`**：工具区域椭圆的短轴长度。
	- **`int orientation`**：椭圆方向。
	- **`int distance`**：工具与表面之间的距离信息，可用于表示悬停。
	- **`int blob_id`**：关联接触区域的分组标识。
	- 这些几何属性由设备驱动上报，输入模块将相应数值写入成员。
- **状态与更新标记**：
	- **`short pen_down`**：输入模块记录的接触按键状态；在 tslib 1.21 的 `input` 模块中，`1/0` 表示接触/无接触，`-1` 表示本条未更新该状态。
	- **`short valid`**：记录的更新标记。
		- **`TSLIB_MT_VALID`**：其中的样本数据更新位，通过 `sample.valid & TSLIB_MT_VALID` 取出。
		- 结果非零：本条带有更新，应用读取记录并更新对应槽位的状态；按下、移动和释放都可以产生更新记录。
		- 结果为 `0`：应用继续使用该槽位已保存的状态。
- **定义依据**：[tslib 1.21 头文件](https://github.com/libts/tslib/blob/1.21/src/tslib.h)。

## 设备初始化与释放

- **说明**：设备初始化包括创建句柄、建立模块链；读取结束后统一释放句柄。
- **调用顺序**：`ts_open` → `ts_config` → 单点或多点读取 → `ts_close`。
- **ts_open**：
	- **原型**：`struct tsdev *ts_open(const char *dev, int nonblock);`
	- **作用**：打开设备，创建保存设备状态的句柄。
	- **参数1**：`dev` —— 输入设备节点路径。
	- **参数2**：`nonblock` —— `0` 为阻塞模式，非零为非阻塞模式；阻塞模式的读取可以等待新输入，非阻塞模式的读取立即返回已有结果。
	- **返回值**：成功返回句柄，失败返回 `NULL`。
	- **资源**：句柄及其内部资源由库创建，由调用者通过 `ts_close` 释放。
- **ts_config**：
	- **原型**：`int ts_config(struct tsdev *ts);`
	- **作用**：按配置文件加载输入模块和处理模块，建立模块链。
	- **参数**：`ts` —— 已打开的设备句柄。
	- **返回值**：成功返回 `0`，失败返回负值。
	- **生效范围**：配置作用于这个句柄；单点、多点以及 raw 读取都使用其关联的模块。
- **ts_fd**：
	- **原型**：`int ts_fd(struct tsdev *ts);`
	- **作用**：取得 tslib 句柄内部保存的设备文件描述符，供 `ioctl` 等文件描述符接口使用。
	- **参数**：`ts` —— 已成功打开的有效设备句柄。
	- **返回值**：该设备的非负文件描述符。
	- **资源**：返回的 fd 与句柄关联同一次设备打开的资源，设备统一由 `ts_close` 关闭。
- **ts_close**：
	- **原型**：`int ts_close(struct tsdev *ts);`
	- **作用**：释放模块链、关闭设备文件描述符并释放句柄内存。
	- **参数**：`ts` —— 尚未关闭的有效句柄。
	- **返回值**：成功返回 `0`，关闭出错返回负值。
	- **资源**：==调用后句柄失效==；应用自己提供的样本缓冲区仍归应用管理。

## 单点读取接口

- **说明**：单点接口向调用者提供一个个 `ts_sample`，连续样本组成点的位置序列。
- **ts_read**：
	- **原型**：`int ts_read(struct tsdev *ts, struct ts_sample *samp, int nr);`
	- **作用**：读取经过模块链处理的单点样本。
	- **参数1**：`ts` —— 已打开并完成配置的设备句柄。
	- **参数2（传地址）**：`samp` —— 应用提供的样本数组，至少容纳 `nr` 个 `ts_sample`。
	- **参数3**：`nr` —— 本次最多读取的单点样本数，单位为“样本”，一般使用 `1`。
	- **返回值**：正值为实际取得的样本数，`0` 表示本次没有输出样本，负值表示失败；只使用返回数量以内的数组元素。
- **ts_read_raw**：
	- **原型**：`int ts_read_raw(struct tsdev *ts, struct ts_sample *samp, int nr);`
	- **作用**：直接读取输入模块解析出的单点样本，绕过后续滤波与校准。
	- **参数1**：`ts` —— 已打开并完成配置的设备句柄。
	- **参数2（传地址）**：`samp` —— 至少容纳 `nr` 个单点样本的数组。
	- **参数3**：`nr` —— 最大样本数。
	- **返回值**：正值为实际取得的样本数，`0` 表示没有输出样本，负值表示失败。

## 多点读取接口

- **说明**：多点接口按“帧 × 槽位”组织数据，每帧包含多个 `ts_sample_mt` 条目。
- **ts_read_mt**：
	- **原型**：`int ts_read_mt(struct tsdev *ts, struct ts_sample_mt **samp, int slots, int nr);`
	- **作用**：读取经过模块链处理的多点帧。
	- **参数1**：`ts` —— 已打开并完成配置的设备句柄。
	- **参数2（传地址）**：`samp` —— 帧指针数组；`samp[i]` 指向第 `i` 帧的槽位数组。
	- **参数3**：`slots` —— 每帧缓冲区可容纳的槽位数量，应覆盖设备使用的槽位编号范围。
	- **参数4**：`nr` —— 本次最多读取的帧数；每一帧都要预先准备 `slots` 个条目。
	- **返回值**：正值为实际取得的帧数，`0` 表示没有输出帧，负值表示失败。
- **ts_read_raw_mt**：
	- **原型**：`int ts_read_raw_mt(struct tsdev *ts, struct ts_sample_mt **samp, int slots, int nr);`
	- **作用**：读取输入模块解析出的多点帧，绕过后续滤波与校准。
	- **参数1**：`ts` —— 已打开并完成配置的设备句柄。
	- **参数2（传地址）**：`samp` —— 包含 `nr` 个帧指针的数组，每个指针指向 `slots` 个条目的存储区。
	- **参数3**：`slots` —— 每帧的槽位容量。
	- **参数4**：`nr` —— 最大帧数。
	- **返回值**：正值为实际取得的帧数，`0` 表示没有输出帧，负值表示失败。
- 读取成功后，遍历各槽位，使用 `valid & TSLIB_MT_VALID` 选出本帧更新的条目。

## Qt 与 tslib 的接入关系

- **说明**：Qt 输入插件可以作为 tslib 的调用者，接收样本并转换为 Qt 窗口系统中的输入事件。
- **两层处理**：
	- **tslib 层**：设备事件解析、模块处理、单点或多点数据输出。
	- **Qt 插件层**：选择读取接口，把取得的数据转换为 Qt 的事件对象。
- **接口与事件**：
	- Qt 5.12.8 的 tslib 插件使用传统单点读取接口，并生成鼠标事件；`QMouseEvent` 表示一个指针的按下、移动和释放。
	- 多点数据需要输入适配层读取多点帧、保留触点身份，并传递给能够表达多个触点的事件对象；`QTouchEvent` 是 Qt 的触摸事件类型。
- **配置入口**：
	- `QT_QPA_PLATFORM` 选择 Qt 平台后端；例如 `linuxfb` 使用 Linux framebuffer 显示接口，即通过显示像素缓冲区输出画面。
	- `QT_QPA_GENERIC_PLUGINS` 指定通用插件；`tslib:/dev/input/eventN` 表示 tslib 插件及其设备路径。
	- 这些环境变量在启动 Qt 程序前设置；模块处理及坐标校准仍由 tslib 的配置决定。
- **参考**：[Qt 5.12.8 tslib 输入插件](https://github.com/qt/qtbase/blob/v5.12.8/src/platformsupport/input/tslib/qtslib.cpp)。

## 应用示例

- **单点读取**：

```c
#include <stdio.h>
#include <tslib.h>

int main(int argc, char **argv)
{
	struct tsdev *ts;
	struct ts_sample samples[2];
	int n;
	int result = 1;

	if (argc != 2)
		return 1; // 需要输入设备节点路径参数

	ts = ts_open(argv[1], 0); // 创建阻塞模式句柄
	if (ts == NULL)
		return 1; // 打开失败，结束程序

	if (ts_config(ts) < 0)
		goto done; // 配置未完成，直接释放句柄

	n = ts_read(ts, samples, 2); // 最多取得两个单点样本
	if (n > 0) {
		for (int i = 0; i < n; ++i)
			printf("x=%d y=%d pressure=%u\n",
				samples[i].x, samples[i].y, samples[i].pressure);
		result = 0;
	}

done:
	if (ts_close(ts) < 0) // 每条结束路径只关闭一次
		result = 1;
	return result;
}
```

- **多点读取**：

```c
#include <linux/input.h>
#include <stdio.h>
#include <sys/ioctl.h>
#include <tslib.h>

int read_multi_frame(struct tsdev *ts)
{
	struct input_absinfo absinfo;
	if (ioctl(ts_fd(ts), EVIOCGABS(ABS_MT_SLOT), &absinfo) < 0)
		return -1; // 查询失败

	int slots = absinfo.maximum - absinfo.minimum + 1;
	if (slots < 1 || slots > 32)
		return -1; // 实际槽位数需落在数组容量内

	struct ts_sample_mt data[32] = {0};
	struct ts_sample_mt *frames[1] = {data};
	int n = ts_read_mt(ts, frames, slots, 1); // 读取一帧

	if (n <= 0)
		return n;

	for (int i = 0; i < slots; ++i) {
		if (data[i].valid & TSLIB_MT_VALID)
			printf("slot=%d id=%d x=%d y=%d\n",
				data[i].slot, data[i].tracking_id,
				data[i].x, data[i].y); // 使用本帧更新的条目
	}
	return n;
}
```

- **读取原始数据**：
	- 单点程序把 `ts_read(ts, samples, 2)` 换为 `ts_read_raw(ts, samples, 2)`，取得输入模块的单点样本。
	- 多点函数把 `ts_read_mt(ts, frames, slots, 1)` 换为 `ts_read_raw_mt(ts, frames, slots, 1)`，取得输入模块的多点帧。
	- 两种替换都保持原缓冲区布局和结果遍历方式，只改变数据经过的处理链。
