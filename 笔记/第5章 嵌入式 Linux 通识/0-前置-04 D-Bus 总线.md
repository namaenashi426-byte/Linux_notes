## D-Bus：进程间通信总线

- **说明**：D-Bus 是 Linux 桌面和系统服务常用的进程间通信机制。一个后台守护进程（通常是 `dbus-daemon`）充当消息总线，服务把自己的对象和接口注册到总线上，客户端通过总线调用方法、读取属性或接收信号。
- **总线**：所有消息经过的消息代理。
	- **system bus**
		- 系统级总线，服务和客户端通过系统权限访问。
		- 常见服务：BlueZ、NetworkManager、ModemManager、systemd。
		- 客户端参数：`--system`。
	- **session bus**
		- 当前登录会话的总线，通常承载桌面应用。
		- 客户端参数：`--session`。
		- 没有桌面会话时，session bus 可能不存在，调用会报无法连接。
	- **地址**
		- 系统总线 socket 常见路径是 `/run/dbus/system_bus_socket`。
		- 客户端一般不需要手写地址，`--system` 会选择默认位置。
		- 会话总线没有固定路径，地址由 `DBUS_SESSION_BUS_ADDRESS` 给出，常见形式如 `unix:path=/run/user/1000/bus`，`--session` 会自动选择。
- **服务名**：目标 D-Bus 服务。
	- 形式类似域名，如 `org.freedesktop.DBus`、`org.freedesktop.NetworkManager`、`org.bluez`等。
	- `org` 是反向域名命名约定的前缀。
- **服务对象**：目标 D-Bus 服务内部的目标对象地址。
	- 以 `/` 分隔，如 `/org/freedesktop/DBus`、`/org/bluez/hci0/dev_<MAC地址>` 等。
	- 只能包含字母、数字、下划线和斜杠；**不能直接出现冒号**，例如应把 `14:0A:02:2F:C0:FF` 写成 `14_0A_02_2F_C0_FF`。
- **接口**：D-Bus 服务会将各种方法（method）、属性（property）或信号（signal）暴露在接口中以供访问。
	- ==**访问接口并不一定要对应目标服务**==，比如做内省时，目标服务可以为你所关注的任一服务，但实际调用的是 `org.freedesktop.DBus.Introspectable` 接口下的 `Introspect` 方法。
- **方法**：D-Bus 服务对应接口的功能函数。
	- 由接口名和方法名共同确定，即通过 `<接口名>.<方法名>` 来描述，如 `org.bluez.Device1.Connect`，末尾的 `Connect` 即方法名。
- **属性**：D-Bus 服务对应接口的状态。
	- 通过标准接口 `org.freedesktop.DBus.Properties` 的 `Get`、`GetAll`、`Set` 访问。
- **信号**：D-Bus 服务对应接口的异步事件。
	- 由服务主动广播，客户端订阅接收，可用 `dbus-monitor --system` 观察。

## dbus-send：调用方法

- **说明**：`dbus-send` 是 D-Bus 自带的命令行客户端，用于发送对应服务的单次方法调用。
- **语法**
```bash
dbus-send [--system|--session] [--print-reply] \
  --dest=<服务名> <对象路径> <接口.方法> [方法参数...]
```
- **参数解析**
	- `--system`：连接系统总线。
	- `--session`：连接当前会话总线。
	- `--print-reply`：等待服务返回并打印；不加时只发送请求而不打印结果。
	- **`--dest`**：调用服务名。
		- 如 `org.bluez`，对应 BlueZ 蓝牙守护进程。
	- **对象路径**：以 `/org/bluez/hci0/dev_14_0A_02_2F_C0_FF` 为例。
		- `/org/bluez`：BlueZ 根对象。
		- `/hci0`：第一块蓝牙控制器。
		- `/dev_14_0A_02_2F_C0_FF`：目标设备（连接对象）的 MAC 地址。
	- **接口.方法**：接口名和方法名通过 `.` 连接。
		- 如 `org.bluez.Device1.Connect`，表示 `org.bluez.Device1` 接口下的 `Connect` 方法。
	- **方法参数**：按方法签名逐个给出，格式为 `类型:值`。
		- 如 `string:example` 即代表传入字符串参数 "example"。
- **示例**：调用 `org.freedesktop.DBus` 服务的 `ListNames` 方法，列出系统总线上的服务名。
```bash
dbus-send --system --print-reply \
  --dest=org.freedesktop.DBus \
  /org/freedesktop/DBus \
  org.freedesktop.DBus.ListNames
```

## 内省

- **说明**：
	- D-Bus 服务的接口由运行中的服务决定。
	- 不同版本、不同厂商构建可能增加参数、修改签名或改变对象路径。
	- 调用前先内省（introspection），了解对应方法签名及其参数需求。
- **内省命令**
	- 通过内省查看服务对象所有接口下的方法签名，命令会返回一段 XML 格式描述。
	- 其中的 `<interface>`、`<method>`、`<arg>` 、`<property>` 和 `<signal>` 分别描述内省出的实际接口、接口方法、方法参数、接口属性和接口信号，其对应的 `</interface>`、`</method>` 等结束符则划定了各自内容的实际包含范围。
```bash
dbus-send --system --print-reply \
  --dest=org.freedesktop.DBus \
  /org/freedesktop/DBus \
  org.freedesktop.DBus.Introspectable.Introspect
```

## 方法签名

- **方法签名**：D-Bus 方法的“参数表”和“返回值表”。方法名说明调用哪个函数，签名说明参数个数、顺序、类型和返回值。
- **参数与返回值**
	- `direction="in"`：调用方传给服务的参数。
	- `direction="out"`：服务返回给调用方的值。
- **签名示例**：可通过内省得到。
```xml
<method name="Get">
  <arg name="name" direction="in" type="s"/>
  <arg name="UUID" direction="in" type="s"/>
  <arg name="value" direction="in" type="v"/>
</method>
```
- **dbus-send 类型对应写法**
```text
s        string:
b        boolean:
y        byte:
n        int16:
q        uint16:
i        int32:
u        uint32:
x        int64:
t        uint64:
d        double:
o        objpath:
v        variant:<类型>:<值>    # 注：此类型为带实际类型标签的类型容器
as       array:string:<值>,...
{...}    dict:<键类型>:<值类型>:<值>,...
```

## system bus 权限策略

- **策略文件**
	- system bus 权限策略由 `/etc/dbus-1/system.d/` 下的对应配置文件定义。
	- `<policy user="...">` 指定用户。
	- `<allow>` 表示允许，`<deny>` 表示拒绝。
	- 权限范围：
		- `own` 允许拥有服务名。
		- `send_destination` 允许向服务发消息。
	- 内容示例：
```xml
<policy user="root">
  <allow own="org.bluez"/>
  <allow send_destination="org.bluez"/>
</policy>
```
