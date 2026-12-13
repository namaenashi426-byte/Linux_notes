## Framebuffer：屏幕显存

- **说明**：framebuffer（帧缓冲）是内核对显示硬件的抽象：把屏幕可见区域表示成一块线性显存，应用通过 `/dev/fbN` 访问这块内存，写入的像素由显示控制器按行扫描输出。
- **设备节点**：
	- `/dev/fb0`、`/dev/fb1`……是字符设备，主设备号为 29，次设备号对应编号。
	- 多个 framebuffer 可以同时存在，例如内置 LCD 与外部显示各对应一个节点。
	- 节点信息可在 `/sys/class/graphics/fb0/` 下查看，`name` 是驱动注册的名字。
- **访问方式**：`open` 打开设备 → `ioctl` 读取屏幕参数 → `mmap` 映射显存 → 按像素地址读写 → `munmap` 释放。

## fb_fix_screeninfo 结构体

- **说明**：定义于 `<linux/fb.h>`，由驱动填充，描述运行期**不变**的显存布局。
- **成员**：
	- **`char id[16]`**：驱动标识字符串。
	- **`unsigned long smem_start`**：显存物理起始地址；用户态不直接使用。
	- **`__u32 smem_len`**：显存总字节数。
	- **`__u32 type`**：显存组织方式，常见 `FB_TYPE_PACKED_PIXELS`（像素连续存放）；`FB_TYPE_PLANES` 表示按位平面存放。
	- **`__u32 visual`**：颜色模型，常见 `FB_VISUAL_TRUECOLOR`（真彩色）；`FB_VISUAL_PSEUDOCOLOR` 表示调色板。
	- **`__u32 line_length`**：一行占用的字节数，包含行末填充。
	- **`__u32 mmio_start` / `mmio_len`**：寄存器映射地址与长度；像素绘制不使用。
- **用途**：==`line_length` 可以决定像素地址中下一行的起点==。

## fb_var_screeninfo 结构体

- **说明**：定义于 `<linux/fb.h>`，描述当前**不变**的显示模式。
- **几何参数**：
	- **`__u32 xres` / `yres`**：可见区域的宽、高（像素）。
	- **`__u32 xres_virtual` / `yres_virtual`**：虚拟区域的宽、高；显存按虚拟区域分配，可以大于可见区域。
	- **`__u32 xoffset` / `yoffset`**：可见区域左上角在虚拟区域中的偏移。
		- `yoffset` 常用于翻页：显存里准备两页，显示哪一页就把 `yoffset` 设为该页起始行。
- **像素参数**：
	- **`__u32 bits_per_pixel`**：每个像素占多少位，常见 16、24、32。
	- **`struct fb_bitfield red` / `green` / `blue` / `transp`**：颜色分量在像素值中的位置。
- **fb_bitfield 成员**：
	- **`__u32 offset`**：该分量最低位在像素值中的位偏移。
	- **`__u32 length`**：该分量占用的位数。
	- **`__u32 msb_right`**：位序标志；普通屏为 `0`，表示最高位在左（正常顺序）。
- **虚拟区域与可见区域**：写入 `(x, y)` 时，实际行号是 `y + yoffset`，列号是 `x + xoffset`；虚拟区域可以比屏幕大，超出的部分不会显示。

## FBIOGET_FSCREENINFO / FBIOGET_VSCREENINFO：查询参数

- **说明**：两个 `ioctl` 请求码定义于 `<linux/fb.h>`，分别把固定参数、可变参数写入调用者提供的结构体；`ioctl` 的通用用法见 [[02 文件 IO#ioctl：设备控制与属性查询| ioctl]]。
- **调用形式**：
	- `ioctl(fd, FBIOGET_FSCREENINFO, &fix)`：`fd` 为已打开的 framebuffer 设备，`&fix` 指向 `struct fb_fix_screeninfo`。
	- `ioctl(fd, FBIOGET_VSCREENINFO, &var)`：`&var` 指向 `struct fb_var_screeninfo`。
- **返回值**：成功返回 `0`；失败返回 `-1`，错误码在 `errno`（如设备不存在、权限不足）。
- **示例**：

```c
int fd = open("/dev/fb0", O_RDWR);
if (fd < 0) {
	perror("open");
	return 1;
}

struct fb_fix_screeninfo fix;
struct fb_var_screeninfo var;
if (ioctl(fd, FBIOGET_FSCREENINFO, &fix) < 0) {
	perror("FBIOGET_FSCREENINFO");
	return 1;
}
if (ioctl(fd, FBIOGET_VSCREENINFO, &var) < 0) {
	perror("FBIOGET_VSCREENINFO");
	return 1;
}

printf("%ux%u, %u bpp, line_length=%u\n",
	   var.xres, var.yres, var.bits_per_pixel, fix.line_length);
```

## mmap：显存映射

- **说明**：`mmap` 把显存的一段物理页映射到进程地址空间，返回一个普通指针；之后通过指针读写像素。
- **原型**：`void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);`
- **参数**：
	- `addr`：期望的映射地址；传 `NULL` 则由内核选择。
	- `length`：映射字节数，取 `fix.line_length * var.yres_virtual`，覆盖虚拟区域；也可以直接取 `fix.smem_len`。
	- `prot`：`PROT_READ | PROT_WRITE`。
	- `flags`：`MAP_SHARED`，写入会落到显存并被显示；绘制 framebuffer 用这一项。
	- `fd`：已打开的 framebuffer 设备。
	- `offset`：显存内偏移，通常为 `0`。
- **返回值**：成功返回映射起始地址；失败返回 `MAP_FAILED`（即 `(void *)-1`），并设置 `errno`。
- **释放**：`munmap(addr, length)` 解除映射；之后该地址不能再访问。
- **示例**：

```c
size_t size = (size_t)fix.line_length * var.yres_virtual;
unsigned char *mem = mmap(NULL, size, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);
if (mem == MAP_FAILED) {
	perror("mmap");
	return 1;
}
/* 通过 mem 读写像素 */
munmap(mem, len);
```

## 像素地址与行字节

- **地址公式**：

```text
像素字节地址 = 起始地址mem
             + (y + var.yoffset) * fix.line_length
             + (x + var.xoffset) * (var.bits_per_pixel / 8)
```

- **说明**：
	- `fix.line_length` 是一行的字节数，可能大于 `xres * bpp / 8`，多出的部分叫行填充（padding）， 因此；必须按 `line_length` 跳行。
	- `bits_per_pixel / 8` 是每个像素占的字节数：16bpp 为 2，24bpp 为 3，32bpp 为 4。
- **内存布局**：

```text
mem ──► ┌────────────── line_length ──────────────┐
        │ (0,0) (1,0) ... (xres-1,0) │ 行填充     │
        │ (0,1) (1,1) ...            │            │
        │ ...                                     │
        │ (0,yres-1) ...                          │
        └─────────────────────────────────────────┘
```

- **越界判断**：

```c
if (x < 0 || y < 0 || x >= (int)var.xres || y >= (int)var.yres)
	return;    /* 屏幕外的点直接丢弃 */
```

- **写入方式**：16bpp 写 `unsigned short`，32bpp 写 `unsigned int`，24bpp 写 3 个字节。

## 颜色位域

- **32bpp ARGB8888**：每个像素 32 位，位域是 8 位 alpha、8 位红、8 位绿、8 位蓝。
- **16bpp RGB565**：每个像素 16 位，位域是 5 位红、6 位绿、5 位蓝。
- **转换代码**：

```c
unsigned short rgb565(unsigned int rgb)
{
	unsigned int r = (rgb >> 16) & 0xff;
	unsigned int g = (rgb >> 8) & 0xff;
	unsigned int b = rgb & 0xff;

	return ((r >> 3) << 11) | ((g >> 2) << 5) | (b >> 3);
}
```

- `r >> 3`：8 位压到 5 位，丢掉低 3 位；`<< 11` 把红放到第 11～15 位。绿、蓝同理。

## 最小绘图程序：清屏、描点、直线

- **说明**：下面是一个可以直接编译运行的完整程序：打开 `/dev/fb0`，查询参数，映射显存，清屏，画一条对角线，再解除映射并关闭设备。为了能直接复制运行，`pack_rgb()`、`put_pixel()`、`draw_line()` 和 `main()` 都放在同一段里。

```c
#include <fcntl.h>
#include <linux/fb.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/ioctl.h>
#include <sys/mman.h>
#include <unistd.h>

struct fb {
	int fd;
	unsigned char *mem;
	size_t map_len;
	struct fb_fix_screeninfo fix;
	struct fb_var_screeninfo var;
};

static unsigned int pack_rgb(const struct fb_var_screeninfo *v, unsigned int rgb)
{
	unsigned int r = (rgb >> 16) & 0xff;
	unsigned int g = (rgb >> 8) & 0xff;
	unsigned int b = rgb & 0xff;

	return ((r >> (8 - v->red.length)) << v->red.offset)
		 | ((g >> (8 - v->green.length)) << v->green.offset)
		 | ((b >> (8 - v->blue.length)) << v->blue.offset);
}

static void put_pixel(struct fb *fb, int x, int y, unsigned int rgb)
{
	if (x < 0 || y < 0 || x >= (int)fb->var.xres || y >= (int)fb->var.yres)
		return;

	unsigned char *p = fb->mem
		+ (size_t)(y + fb->var.yoffset) * fb->fix.line_length
		+ (size_t)(x + fb->var.xoffset) * (fb->var.bits_per_pixel / 8);
	unsigned int v = pack_rgb(&fb->var, rgb);

	if (fb->var.bits_per_pixel == 32) {
		*(unsigned int *)p = v | 0xff000000;
	} else if (fb->var.bits_per_pixel == 16) {
		*(unsigned short *)p = (unsigned short)v;
	} else {
		p[fb->var.red.offset / 8] = (v >> fb->var.red.offset) & 0xff;
		p[fb->var.green.offset / 8] = (v >> fb->var.green.offset) & 0xff;
		p[fb->var.blue.offset / 8] = (v >> fb->var.blue.offset) & 0xff;
	}
}

static void draw_line(struct fb *fb, int x0, int y0, int x1, int y1, unsigned int rgb)
{
	int dx = abs(x1 - x0);
	int dy = -abs(y1 - y0);
	int sx = x0 < x1 ? 1 : -1;
	int sy = y0 < y1 ? 1 : -1;
	int err = dx + dy;

	while (1) {
		put_pixel(fb, x0, y0, rgb);
		if (x0 == x1 && y0 == y1)
			break;
		int e2 = 2 * err;
		if (e2 >= dy) {
			err += dy;
			x0 += sx;
		}
		if (e2 <= dx) {
			err += dx;
			y0 += sy;
		}
	}
}

int main(void)
{
	struct fb fb;
	memset(&fb, 0, sizeof(fb));
	fb.fd = open("/dev/fb0", O_RDWR);
	if (fb.fd < 0) {
		perror("open");
		return 1;
	}
	if (ioctl(fb.fd, FBIOGET_FSCREENINFO, &fb.fix) < 0 ||
		ioctl(fb.fd, FBIOGET_VSCREENINFO, &fb.var) < 0) {
		perror("ioctl");
		return 1;
	}

	fb.map_len = (size_t)fb.fix.line_length * fb.var.yres_virtual;
	fb.mem = mmap(NULL, fb.map_len, PROT_READ | PROT_WRITE, MAP_SHARED, fb.fd, 0);
	if (fb.mem == MAP_FAILED) {
		perror("mmap");
		return 1;
	}

	for (unsigned int y = 0; y < fb.var.yres; ++y)
		memset(fb.mem + (size_t)(y + fb.var.yoffset) * fb.fix.line_length,
			   0, (size_t)fb.var.xres * (fb.var.bits_per_pixel / 8));

	draw_line(&fb, 0, 0, fb.var.xres - 1, fb.var.yres - 1, 0x00ff00);

	munmap(fb.mem, fb.map_len);    /* 解除映射后不能再访问 fb.mem */
	close(fb.fd);
	return 0;
}
```

- **代码说明**：
	- `open`、`ioctl`、`mmap` 每一步失败都直接返回，避免在映射失败后继续写空指针。
	- 清屏是逐行 `memset` 0；只适用于黑色背景，其他颜色要按像素写。
	- `draw_line` 的 `dx`、`dy` 是整数；`err` 决定下一步走 x 还是走 y。
- **走法示例**：从 `(0,0)` 到 `(5,2)`，`dx=5`、`dy=-2`、`err=3`，依次画：
	- `(0,0) → (1,0) → (2,1) → (3,1) → (4,2) → (5,2)`。
	- 第 1 步：`e2=6`，`6 >= -2` 走 x，`6 <= 5` 不成立，所以只走 x。
	- 第 2 步：`e2=2`，两个条件都成立，x、y 各走一步，得到 `(2,1)`。
	- 之后重复同样的判断。
- **编译**：`gcc -Wall -Wextra -o fb_min fb_min.c`；板端把 `gcc` 换成交叉编译器。

## 矩形：描边与填充

- **说明**：矩形就是四条边；填充就是每一行画一条横线。先写一个横线函数，描边和填充都复用它。
- **横线**：

```c
static void hline(struct fb *fb, int x0, int x1, int y, unsigned int rgb)
{
	if (x0 > x1) {
		int t = x0;
		x0 = x1;
		x1 = t;
	}
	for (int x = x0; x <= x1; ++x)
		put_pixel(fb, x, y, rgb);
}
```

- **描边**：

```c
static void draw_rect(struct fb *fb, int x, int y, int w, int h, unsigned int rgb)
{
	if (w <= 0 || h <= 0)
		return;
	hline(fb, x, x + w - 1, y, rgb);          /* 上 */
	hline(fb, x, x + w - 1, y + h - 1, rgb);  /* 下 */
	for (int j = y; j <= y + h - 1; ++j) {    /* 左、右 */
		put_pixel(fb, x, j, rgb);
		put_pixel(fb, x + w - 1, j, rgb);
	}
}
```

- **填充**：

```c
static void fill_rect(struct fb *fb, int x, int y, int w, int h, unsigned int rgb)
{
	if (w <= 0 || h <= 0)
		return;
	for (int j = y; j < y + h; ++j)
		hline(fb, x, x + w - 1, j, rgb);
}
```

- **例子**：`draw_rect(&fb, 10, 10, 120, 60, 0xff0000);` 画左上角 `(10,10)`、宽 120、高 60 的红色边框；把 `draw_rect` 换成 `fill_rect` 就是实心矩形。
- **注意**：右下边界是 `x + w - 1`、`y + h - 1`；写成 `x + w` 会多画一列/一行。

## 圆：中点算法

- **说明**：直接算 `x² + y² = r²` 要开方；中点算法只用整数加减，先算 1/8 圆弧，再对称出 8 个点。
- **八对称**：圆心 `(cx, cy)`，圆弧上一点 `(x, y)`，同时画 `(cx±x, cy±y)` 和 `(cx±y, cy±x)`，共 8 个点；循环里只维护一组 `x`、`y`。
- **每一步**：
	- 从 `(r, 0)` 开始，`err = 1 - r`。
	- 每轮先画 8 个点，再 `y++`。
	- `err < 0`：只走 y，`err += 2*y + 1`。
	- `err >= 0`：同时把 x 减一，`err += 2*(y - x) + 1`。
- **代码**：

```c
static void draw_circle(struct fb *fb, int cx, int cy, int r, unsigned int rgb)
{
	if (r < 0)
		return;

	int x = r;
	int y = 0;
	int err = 1 - r;

	while (x >= y) {
		put_pixel(fb, cx + x, cy + y, rgb);
		put_pixel(fb, cx + y, cy + x, rgb);
		put_pixel(fb, cx - y, cy + x, rgb);
		put_pixel(fb, cx - x, cy + y, rgb);
		put_pixel(fb, cx - x, cy - y, rgb);
		put_pixel(fb, cx - y, cy - x, rgb);
		put_pixel(fb, cx + y, cy - x, rgb);
		put_pixel(fb, cx + x, cy - y, rgb);

		++y;
		if (err < 0) {
			err += 2 * y + 1;
		} else {
			--x;
			err += 2 * (y - x) + 1;
		}
	}
}
```

- **r=5 的前几步**：
	- 起点 `(5,0)`、`err=-4`；画完 8 个点后 `y=1`，`err` 变成 `-1`。
	- `(5,1)`、`err=-1`；`y=2` 后 `err` 变成 `4`。
	- `(5,2)`、`err=4`；`y=3` 时把 x 减到 4，`err` 变成 `3`。
	- 下一轮 `(4,3)`；`y=4` 时 x 减到 3，循环结束。
- **填充**：逐行算半宽 `half`，满足 `half² + dy² <= r²`；`dy` 增大时 `half` 单调减小，用整数比较调整，不需要开方。

```c
static void fill_circle(struct fb *fb, int cx, int cy, int r, unsigned int rgb)
{
	if (r < 0)
		return;

	int half = r;

	for (int dy = 0; dy <= r; ++dy) {
		while (half > 0 && half * half + dy * dy > r * r)
			--half;
		hline(fb, cx - half, cx + half, cy + dy, rgb);
		hline(fb, cx - half, cx + half, cy - dy, rgb);
	}
}
```

- **例子**：`draw_circle(&fb, 200, 200, 50, 0xffff00);` 以 `(200,200)` 为圆心、半径 50 画黄色圆；`fill_circle` 同理画实心圆。

## 三角形：边函数填充

- **说明**：把三条边看成有向线段；点在某条边的左侧还是右侧，用边函数算一个正负号。三个符号相同的点就在三角形内。
- **边函数**：对边 `a → b` 和点 `p`：

```text
E(a, b, p) = (p.x - a.x) * (b.y - a.y) - (p.y - a.y) * (b.x - a.x)
```

- **判断**：`E` 的符号表示 `p` 在边的左侧还是右侧；三条边的符号全部非负或全部非正时，点在三角形内（边界上的点也算）。
- **例子**：三角形 `(0,0)、(4,0)、(0,4)`：
	- 点 `(1,1)` 的三个 E 值是 `-8、-4、-4`，符号相同，在内部。
	- 点 `(3,3)` 的三个 E 值是 `8、-12、-12`，符号不同，在外部。
- **代码**：

```c
static long edge(int ax, int ay, int bx, int by, int px, int py)
{
	return (long)(px - ax) * (by - ay) - (long)(py - ay) * (bx - ax);
}

static int min3(int a, int b, int c)
{
	int m = a < b ? a : b;
	return m < c ? m : c;
}

static int max3(int a, int b, int c)
{
	int m = a > b ? a : b;
	return m > c ? m : c;
}

static void fill_triangle(struct fb *fb, int x0, int y0, int x1, int y1,
						  int x2, int y2, unsigned int rgb)
{
	int minx = min3(x0, x1, x2);
	int maxx = max3(x0, x1, x2);
	int miny = min3(y0, y1, y2);
	int maxy = max3(y0, y1, y2);

	if (minx < 0) minx = 0;
	if (miny < 0) miny = 0;
	if (maxx >= (int)fb->var.xres) maxx = fb->var.xres - 1;
	if (maxy >= (int)fb->var.yres) maxy = fb->var.yres - 1;

	for (int y = miny; y <= maxy; ++y) {
		for (int x = minx; x <= maxx; ++x) {
			long w0 = edge(x1, y1, x2, y2, x, y);
			long w1 = edge(x2, y2, x0, y0, x, y);
			long w2 = edge(x0, y0, x1, y1, x, y);
			if ((w0 >= 0 && w1 >= 0 && w2 >= 0) ||
				(w0 <= 0 && w1 <= 0 && w2 <= 0))
				put_pixel(fb, x, y, rgb);
		}
	}
}
```

- **注意**：
	- 循环范围是三角形的包围盒；面积越大，逐点判断的次数越多。
	- 三点共线时面积为 0，按线段处理。
	- 坐标要先裁剪到屏幕范围，避免包围盒过大。
