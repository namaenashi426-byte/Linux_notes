## QProcess：子进程管理

- **说明**：Qt 的跨平台子进程管理类，用来启动、查询、停止外部程序，并通过信号接收启动、结束和错误事件。
- **头文件**：`<QProcess>`
- **对象关系**
	- `QProcess` 对象是父进程中的管理器，不是子进程本身；
	- 子进程由 `QProcess` 创建；
	- `QProcess` 有 parent 时，由 Qt 对象树管理生命周期。
- **术语**
	- 子进程：由当前程序启动的另一个程序，如 `worker`。
	- 信号：Qt 对象在事件发生时发出的通知，如 `started`、`finished`。
- **示例**

```cpp
QProcess *player = new QProcess(&window);  // parent 为 window，由对象树管理
```

> [!note] 注
> `QProcess` 的 `finished` 是 Qt 信号，和 Linux 的 `SIGTERM` 等进程信号不是同一个概念。

## start函数：启动子进程

- **说明**：请求启动一个外部程序。==异步执行==。
- **原型**：`void start(const QString &program, const QStringList &arguments, OpenMode mode = ReadWrite);`
- **参数**
	- `program`：程序名或路径，如 `"worker"`。
	- `arguments`：参数列表，如 `QStringList("/opt/vehicle/media/test.wav")`。
	- `mode`：子进程通道的读写模式，默认 `ReadWrite`；不读取输出时通常不用改。
- **返回值**：`void`。启动结果通过 `started` 或 `errorOccurred` 通知。
- **流程**
	- 调用后进入 `Starting`，子进程会先 `fork` 当前进程；
	- 子进程成功 `exec` 后进入 `Running`，并发出 `started`；
	- 启动失败时进入 `NotRunning`，发出 `errorOccurred(FailedToStart)`。
- **示例**

```cpp
QStringList args;
args << "/opt/vehicle/media/test.wav";

player->start("worker", args);  // 异步启动，立即返回
```

## state函数：查询进程状态

- **说明**：查询子进程当前状态。
- **原型**：`QProcess::ProcessState state() const;`
- **返回值**：`ProcessState` 枚举。

| 状态 | 含义 |
|---|---|
| `QProcess::NotRunning` | 没有子进程 |
| `QProcess::Starting` | 已请求启动，等待 exec 结果 |
| `QProcess::Running` | 子进程正在运行 |

- **示例**

```cpp
if (player->state() == QProcess::NotRunning) {
    player->start("worker", args);  // 只有未运行时才启动
}
```

## started信号：进程启动成功

- **说明**：子进程成功 exec 后发出。
- **原型**：`void started();`
- **含义**
	- 程序已经成功启动；
	- 但不代表文件、声卡、网络等业务资源已经准备好。
- **示例**

```cpp
QObject::connect(player, &QProcess::started, [&]() {
    // 进程已启动；这里不能假设目标程序已经完成业务初始化
    statusLabel->setText("Playing");
});
```

## finished信号：进程结束

- **说明**：子进程结束时发出。
- **原型**：`void finished(int exitCode, QProcess::ExitStatus exitStatus);`
- **参数**
	- `exitCode`：进程退出码；
	- `exitStatus`：`NormalExit` 或 `CrashExit`。
- **注意**
	- Qt 5 的 `finished` 有两个重载，连接时可用 `static_cast` 或 `QOverload` 明确选择带两个参数的重载；
	- `NormalExit` 不代表业务成功，仍要检查 `exitCode`；
	- 主动 `terminate()` 也可能使退出状态成为 `CrashExit`。
- **示例**

```cpp
QObject::connect(player,
    static_cast<void (QProcess::*)(int, QProcess::ExitStatus)>(&QProcess::finished),
	[&](int exitCode, QProcess::ExitStatus exitStatus) {
        if (exitStatus == QProcess::NormalExit && exitCode == 0) {
            statusLabel->setText("Finished");
        } else {
            statusLabel->setText("Playback error");
        }
    });
```

## ExitStatus枚举：进程退出状态

- **说明**：描述子进程是正常结束，还是被信号异常终止。
- **类型**：`QProcess::ExitStatus`
- **取值**

| 取值                     | 含义                    |
| ---------------------- | --------------------- |
| `QProcess::NormalExit` | 进程**正常退出**，退出码由程序自己给出 |
| `QProcess::CrashExit`  | 进程**被信号终止或异常结束**      |

- **行为**
	- `finished` 的第二个参数就是 `ExitStatus`；
	- `exitStatus` 可在进程结束后查询；
	- `terminate()` 发送 `SIGTERM`，进程被信号杀死时通常是 `CrashExit`；
	- `NormalExit` 只表示“进程主动退出”，不代表业务成功，==🔴仍需检查进程退出码==。
- **示例**

```cpp
if (exitStatus == QProcess::NormalExit) {
    statusLabel->setText("normal exit");   // 仍要检查 exitCode
} else {
    statusLabel->setText("crash exit");    // 被信号终止
}
```

## exitCode：进程退出码

- **说明**：获取进程结束时的退出码，通常 0 表示成功，非 0 表示程序自己报告的失败。
- **原型**：`int exitCode() const;`
- **返回值**：进程退出码。
- **行为**
	- `finished(int exitCode, ...)` 的第一个参数就是退出码；
	- `CrashExit` 时的退出码无效，换言之，==🔴只有 `NormalExit` 时的退出码才有意义==。
	- 判断成功应同时看 `exitStatus == QProcess::NormalExit` 和 `exitCode == 0`，不能只看其中一个。
- **示例**

```cpp
if (exitStatus == QProcess::NormalExit && exitCode == 0) {
    statusLabel->setText("success");
} else if (exitStatus == QProcess::NormalExit) {
    statusLabel->setText("worker reported an error");  // 正常结束但非零
} else {
    statusLabel->setText("terminated by signal");     // 无效退出码
}
```

## errorOccurred信号：发生进程错误

- **说明**：子进程在启动失败、异常终止或遇到其他错误时发出。
- **原型**：`void errorOccurred(QProcess::ProcessError error);`
- **参数**：`ProcessError` 枚举。

| 错误              | 含义                                              |
| --------------- | ----------------------------------------------- |
| `FailedToStart` | **程序启动失败**，如找不到、权限不足                            |
| `Crashed`       | **进程异常终止**，包括被信号终止                              |
| `Timedout`      | `waitForStarted()` / `waitForFinished()` **超时** |
| `WriteError`    | **向子进程写数据失败**                                   |
| `ReadError`     | **从子进程读数据失败**                                   |
| `UnknownError`  | 其它错误                                            |

- **注意**
	- ==🔵`Crashed` 不一定是程序 bug==，`terminate()` 发送 `SIGTERM`、`SIGKILL`，使进程被信号终止时也可能报告 `Crashed`；
- **示例**

```cpp
QObject::connect(player, &QProcess::errorOccurred,
	[&](QProcess::ProcessError error) {
    if (error == QProcess::FailedToStart) {
        statusLabel->setText("worker not found");
    } else if (error == QProcess::Crashed) {
        statusLabel->setText("process terminated by signal");
    }
});
```

## terminate函数：请求退出

- **说明**：请求子进程正常退出。Unix 下发送 `SIGTERM`。
- **原型**：`void terminate();`
- **返回值**：`void`。
- **行为**
	- 只是请求，不保证进程立即结束；
	- 进程可以捕获、忽略或阻塞 `SIGTERM`；
	- 结束结果仍通过 `finished` 通知。
- **示例**

```cpp
if (player->state() != QProcess::NotRunning) {
    player->terminate();  // 请求退出，等待 finished
}
```

## kill函数：强制终止

- **说明**：强制终止子进程。相当于发送 `SIGKILL`。
- **原型**：`void kill();`
- **返回值**：`void`。
- **行为**
	- `SIGKILL` 不能捕获、不能忽略、不能阻塞；
	- 进程没有清理机会；
	- 适合 `terminate()` 超时后的后备。
- **示例**

```cpp
if (player->state() != QProcess::NotRunning) {
    player->kill();  // 强制终止
}
```

## waitForFinished函数：等待进程结束

- **说明**：阻塞当前线程，等待子进程结束。
- **原型**：`bool waitForFinished(int msecs = 30000);`
- **参数**：`msecs` 为最长等待毫秒数；超时返回 `false`。
- **返回值**
	- `true`：进程已结束；
	- `false`：超时或错误。
- **注意**
	- ==🟠会阻塞当前线程==；
	- 不要在日常 UI 操作里长时间调用；
	- 更适合退出清理等允许短暂阻塞的位置。
- **示例**

```cpp
player->terminate();
if (!player->waitForFinished(1000)) {
    player->kill();                    // 1 秒未退出，强制终止
    player->waitForFinished(1000);     // 再等待一次
}
```

## aboutToQuit信号：应用退出前的清理

- **说明**：`QCoreApplication` 在事件循环即将退出时发出的信号，用于执行应用级清理。
- **原型**：`void aboutToQuit();`
- **触发时机**
	- `QCoreApplication::quit()` 被调用；
	- 最后一个窗口关闭导致事件循环退出；
	- 事件循环正常返回之前。
- **行为**
	- 只表示“Qt 事件循环准备退出”，不是某个子进程的结束信号；
	- 可以在这里停止子进程、等待其结束、保存配置；
	- 不应在这里做长时间阻塞操作；
	- `SIGKILL`、崩溃或 `_exit()` 不会触发该信号。
- **示例**

```cpp
QObject::connect(&app, &QCoreApplication::aboutToQuit, [&]() {
    shuttingDown = true;                  // 退出标志置位
    player->terminate();
    if (!player->waitForFinished(1000)) {
        player->kill();
        player->waitForFinished(1000);
    }
});
```

> [!note] 注
> `aboutToQuit` 属于应用事件循环；`QProcess::finished` 属于某个子进程。两者不是同一个层级。

## QProcess 完整示例：启动、运行、停止

```cpp
QProcess *player = new QProcess(&window);
QStringList args;
args << "/opt/vehicle/media/test.wav";

QObject::connect(player, &QProcess::started, [&]() {
    statusLabel->setText("Playing");   // exec 成功，不代表已出声
});

QObject::connect(player,
    static_cast<void (QProcess::*)(int, QProcess::ExitStatus)>(&QProcess::finished),
    [&](int exitCode, QProcess::ExitStatus exitStatus) {
        statusLabel->setText("Stopped"); // 进程已结束
    });

QObject::connect(player, &QProcess::errorOccurred,
    [&](QProcess::ProcessError error) {
        statusLabel->setText("Error");  // 启动失败或异常终止
    });

player->start("worker", args);           // 进入 Starting
// ... 用户点击停止 ...
player->terminate();                    // 发 SIGTERM，等待 finished
```

## setupChildProcess函数：子进程 exec 前的钩子

- **说明**：`QProcess` 的 protected 虚函数，==🟢在子进程 `fork` 之后、`exec` 目标程序之前执行==。
- **原型**：`virtual void setupChildProcess();`
- **限制**
	- 只在子进程中执行，不在父进程里执行；
	- 适合设置父死信号、信号处置、文件描述符等；
	- 不能操作父进程的 Qt 界面、窗口或主线程对象；
	- 没有返回值；设置失败时应在子进程里 `_exit()`，不要再 `exec`；
	- 主要用于 Unix；不是所有平台都调用这个钩子。
- **示例**

```cpp
/* 需要包含 <csignal> */
class ChildProcess : public QProcess
{
protected:
    void setupChildProcess() override
    {
        /* 子进程会继承父进程的信号处置；这里恢复默认，
         * 避免目标程序继承父进程的 SIGINT/SIGTERM 处理器。 */
        ::signal(SIGINT, SIG_DFL);
        ::signal(SIGTERM, SIG_DFL);

        /* 其它子进程专属设置也放在这里，例如 prctl、fd、umask。 */
    }
};
```

> [!note] 注
> 需要在子进程里设置父死信号时，可在 `setupChildProcess()` 中调用 `prctl(PR_SET_PDEATHSIG, SIGKILL)`，`prctl` 的通用接口、其他选项和完整示例见[[05 进程信号处理#^f42354| prctl函数]]。
