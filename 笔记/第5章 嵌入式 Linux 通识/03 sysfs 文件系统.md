## sysfs 文件系统

- **说明**：
	- sysfs 是 Linux 内核中的一种特殊虚拟文件系统，用于向用户空间提供内核设备和驱动程序的信息。它在 Linux 内核 2.6 版本中引入，旨在替代和扩展早期的 proc 文件系统。sysfs 提供了一种统一的接口，用于查看和操作设备、驱动程序、文件系统等内核对象。
- **目录结构**：
	- /sys/devices：表示系统中的**物理设备**，每个子目录对应一个设备。
	- /sys/class：表示系统中的**设备类别**（如网络设备、块设备等），子目录按类别分类。
	- /sys/block：表示**块设备**（如硬盘、USB 存储设备等）。
	- /sys/bus：表示系统**总线类型**（如 PCI、USB 等），每个子目录对应一个总线。
	- /sys/kernel：表示**内核参数和信息**，如调度器参数、内核模块等。
	- /sys/module：表示加载的**内核模块**，每个子目录对应一个模块，包含模块参数和状态信息。

## 通过 sysfs 操作 GPIO

- **操作目录**：**/sys/class/gpio**。
- **目录结构**：
	- **export**：导出对应 GPIO 引脚，使其能够被操作。
		- 如 `echo 131 > /sys/class/gpio/export`：导出引脚编号为 `131` 的 gpio，这时对应的操作子目录 `gpio131/` 才会出现在本目录下，才能进行操作。
		- 引脚编号计算公式：**`基值 + off_set`**。
			- `基值` 为该 gpio 所属组控制器中最小的 GPIO 引脚编号。
				- **`基值 = (组号 - 1) * N`** 
				- `组号` 为该 GPIO 组控制器的组编号。
				- `N` 为该 gpio 所属组控制器的 GPIO 总引脚数量。
			- `off_set` 为该 gpio 在其所属组控制器的相对编号。
			- 示例：
				- GPIO5_3，`组号=5`，`N=32`，`off_set=3`，计算结果即为 131。
	- **unexport**：删除导出的 GPIO 引脚。
	- gpiochip\*：GPIO 组控制器目录。
		- base：
			- 该组控制器中最小的 GPIO 引脚编号 。
		- label：
			- 该组控制器标签。
		- ngpio：
			- 该组控制器的 GPIO 总引脚数量（N）。
	- gpio\*：已导出的可控制的 GPIO 目录。
		- direction：
			- 配置 GPIO 输入输出模式（方向），`out` 或 `in`。
		- active_low：
			- 配置 GPIO 引脚极性，`0` 不反相、`1` 反相。
		- value：
			- 配置 GPIO 引脚电平，`0` 低电平，`1` 高电平；
			- 方向为 `out` 时可读可写，方向为 `in` 时只读（写会报 `Operation not permitted`）。
		- edge：
			- 配置 GPIO 中断触发方式，可选 `none` / `rising` / `falling` / `both`；
			- 需先把方向设为 `in`，再用 `poll` 监听 `value` 的可读事件。
- **操作流程示例**

```bash
echo 131 > /sys/class/gpio/export             # 导出，出现 gpio131/
echo out > /sys/class/gpio/gpio131/direction  # 设为输出，同时置低电平
echo 1   > /sys/class/gpio/gpio131/value      # 输出高电平
cat        /sys/class/gpio/gpio131/value      # 读回当前电平
echo 131 > /sys/class/gpio/unexport           # 用完释放
```

## 通过 sysfs 操作 backlight（屏幕背光亮度）

- **操作目录**：**/sys/class/backlight/backlight**。
- **目录结构**：
	- brightness：亮度。
	- max_brightness：最大亮度等级。