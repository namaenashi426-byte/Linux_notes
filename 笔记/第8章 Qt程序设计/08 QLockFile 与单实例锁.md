## QLockFile：锁文件

- **说明**：用锁文件限制同一路径上的多个进程同时运行；==常用于防止同一个程序被重复启动==。
- **头文件**：`<QLockFile>`
- **要点**
	- 锁只对使用**同一个锁文件路径**的进程有效。
	- `QLockFile` 对象是栈对象；正常析构时会删除锁文件并释放锁，但当进程被 `SIGKILL` 时析构不会执行，锁文件可能残留。
	- 它只是**拒绝新实例**，而非“杀掉”旧实例。
- **术语**
	- 锁文件：记录当前持锁者信息的文件。
	- 陈旧锁（stale lock）：持锁进程已经死亡，或文件年龄超过 `staleLockTime` 的锁文件。
	- 协作锁：只有使用同一锁路径的程序才会遵守，不是安全边界。

## QLockFile构造函数：指定锁文件

- **说明**：创建锁对象，但此时还没有真正加锁。
- **原型**：`QLockFile(const QString &fileName);`
- **参数**：`fileName` 为锁文件路径，如 `/tmp/my_app/my_app.lock`。
- **返回值**：构造函数无返回值。
- **注意**
	- 父目录必须存在，否则创建锁文件会失败；
	- 锁文件路径要固定，不要一次用 `/tmp/a.lock`、一次用 `/var/run/a.lock`。
- **示例**

```cpp
QLockFile lock("/tmp/my_app/my_app.lock");  // 只创建对象，尚未加锁
```

## tryLock函数：尝试创建并获取锁

- **说明**：尝试创建锁文件并获取锁，最多等待指定时间。
- **原型**：`bool tryLock(int timeout = 0);`
- **参数**：`timeout` 为最长等待毫秒数；`0` 表示不等待，负数表示一直等待。
- **返回值**
	- `true`：成功获得锁；
	- `false`：没有获得锁，具体原因用 `error()` 查看。
- **注意**
	- 不能只根据 `false` 就认为“已有实例”，也可能是权限或 I/O 错误。
- **流程**
	- `tryLock()` 在等待时间内反复尝试；遇到 `LockFailedError` 时才进入陈旧锁判断。
	- **创建**：用 `open(..., O_CREAT | O_EXCL)` 原子创建锁文件；成功即获得锁，文件已存在则继续流程。
	- **读取**：锁文件记录 PID、进程名、主机名、机器 ID、启动 ID。
	- **判断**：同主机上 PID 不存在、进程名不匹配、机器启动 ID 变化，都会被视为陈旧。
	- **删除**：活进程仍持有 `flock` 时删除失败；死进程的内核锁已释放，才可能成功。
	- **重试**：删除成功后回到创建步骤，重新创建锁文件；创建成功才真正获得锁。
- **术语**
	- `O_EXCL`：文件存在时创建失败，创建与检查是原子的。
	- `flock`：Unix 文件锁，用来保护锁文件本身。
- **示例**

```cpp
if (!lock.tryLock(200)) {          // 最多等 200 ms
    // 先看 error()，再决定提示内容
    return 1;
}
```

## error函数：查看加锁失败原因

- **说明**：`tryLock()` 返回 `false` 后，用 `error()` 区分失败原因。
- **原型**：`QLockFile::LockError error() const;`
- **返回值**：`LockError` 枚举。

| 错误 | 含义 |
|---|---|
| `NoError` | 没有错误，通常表示已成功 |
| `LockFailedError` | 另一个进程持有锁 |
| `PermissionError` | 锁文件无法创建，通常是父目录权限不足 |
| `UnknownError` | 其它错误，如磁盘满 |

- **示例**

```cpp
if (!lock.tryLock(200)) {
    if (lock.error() == QLockFile::LockFailedError) {
        qWarning("another instance is running");
    } else if (lock.error() == QLockFile::PermissionError) {
        qWarning("cannot create lock file: permission denied");
    } else {
        qWarning("cannot create lock file: unknown error");
    }
    return 1;
}
```

## unlock函数与析构：释放锁

- **说明**：释放锁并删除锁文件。
- **原型**：`void unlock();`
- **返回值**：`void`。
- **行为**
	- 正常退出时 `QLockFile` 析构会自动调用 `unlock()`；
	- 也可以手动调用；
	- 不要删除仍在使用中的锁文件；
	- `SIGKILL` 下析构不会执行，锁文件会残留，由下次 `tryLock()` 处理。
- **示例**

```cpp
lock.unlock();                     // 手动释放；通常交给析构即可
```

## 单实例示例

```cpp
#include <QApplication>
#include <QDir>
#include <QLockFile>
#include <QDebug>

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);

    QDir().mkpath("/tmp/my_app");  // 确保锁文件父目录存在

    QLockFile lock("/tmp/my_app/my_app.lock");
    // 这里不设置年龄策略，沿用 QLockFile 默认 30 秒检查

    if (!lock.tryLock(200)) {
        if (lock.error() == QLockFile::LockFailedError) {
            qWarning("my_app is already running");
        } else {
            qWarning("cannot create lock file");
        }
        return 1;
    }

    return app.exec();             // 正常退出时 lock 析构，释放锁
}
```

