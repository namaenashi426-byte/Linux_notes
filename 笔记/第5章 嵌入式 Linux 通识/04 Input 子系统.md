## 库文件（linux-input.h）

- **说明**：`<linux/input.h>`。

## input设备节点

- **说明**：/dev/input/。

## 已注册输入设备

- **说明**：/proc/bus/input/devices。

## input_event结构体

- **说明**：来自`<linux/input.h>`，input子系统转换而来的对应的“输入事件结构体”。
- **结构体成员**：
	- `type`：事件类型，有
		- `EV_KEY`：按键事件
		- `EV_REL`：相对轴事件。
		- `EV_ABS`：绝对轴事件。
		- `EV_SYN`：同步事件。
	- `code`：事件编号，如在“按键事件”中，对应按下的键码。
	- `value`：事件值，如在“按键事件”中，对应0、1、2分别对应“松开”、“按下”、“长按”。

## 绝对轴与轴编码

- **绝对轴**：input子系统的一种输入事件类型（`EV_ABS`），可以上报诸如横坐标、纵坐标、当前槽位编号等取值。
- **轴编码**：用于标识具体的绝对轴，例如：
	- **`ABS_X`**：单点横坐标轴，取值表示设备上报的横向位置。
	- **`ABS_Y`**：单点纵坐标轴，取值表示设备上报的纵向位置。
	- **`ABS_MT_SLOT`**：多点槽位选择轴，取值表示当前选择的槽位编号；槽位用于保存一个触点的状态。
		- 槽位从 `0` 开始编号；若范围为 `0～9`，则共有 `9 - 0 + 1 = 10` 个槽位。

## input_absinfo 结构体

- **说明**：来自 `<linux/input.h>`，保存查询到的绝对轴属性。
- **结构体成员**：以下成员均为 `__s32`，即有符号 32 位整数。
	- **`value`**：当前值，查询槽位轴时为当前选中的槽位编号。
	- **`minimum`**：最小值。
	- **`maximum`**：最大值。
	- **`fuzz`**：过滤数值抖动的阈值。
	- **`flat`**：手柄接口使用的中心平坦区，其中的值按 `0` 报告。
	- **`resolution`**：位置轴每毫米对应的坐标单位数；`0` 表示驱动未提供这项分辨率。

## EVIOCGABS：ioctl 参数

- **说明**：指定要查询哪个绝对轴的属性，定义于 `<linux/input.h>`；`ioctl` 的用法见[[02 文件 IO#ioctl：设备控制与属性查询| ioctl]]。
- **使用示例**：
	- `ioctl(fd, EVIOCGABS(ABS_MT_SLOT), &absinfo)`。
		- **`fd`**：已打开的输入设备描述符。
		- **`EVIOCGABS(ABS_MT_SLOT)`**：查询槽位轴的属性。
		- **`&absinfo`**：将查询结果写入 `input_absinfo` 结构体变量。

```c
struct input_absinfo absinfo;
if (ioctl(fd, EVIOCGABS(ABS_MT_SLOT), &absinfo) == 0) {
	int slots = absinfo.maximum - absinfo.minimum + 1;
	printf("slots=%d\n", slots); // 使用查询结果
} else {
	perror("ioctl");
}
```

- **结果**：例如 `minimum=0、maximum=9`，计算得到 `slots=10`。

