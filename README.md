# Spheniscidae

仿照 Windows Workflow Foundation 的“书签”机制写的迷你工作流引擎：流程由一串书签组成，执行到某个书签时可以暂停并把状态存盘，下次从书签处继续执行。

A tiny workflow engine that borrows the “bookmark” idea from Windows Workflow Foundation: a process is a chain of named bookmarks, execution can pause at a bookmark, be persisted to disk, and resume from there later.

## 核心概念

| 类 | 作用 |
|---|---|
| `Framework/Bookmark.cs` | 书签：一个名字，加上恢复执行时要调用的回调 |
| `Framework/WorkflowContext.cs` | 登记书签；`Execute(name, payload)` 按名字执行某个书签；执行后可持久化 |
| `Framework/IActivity.cs` | 活动接口，每个步骤写成一个 Activity |
| `Framework/Storage.cs` | 把书签列表序列化到本地文件，下次启动时读回来 |
| `Infrastructure/MessageBus.cs` | 输出消息到控制台 |

## 示例：请假审批

`Program.cs` 里演示的是一条请假流程：

```
程序员提出请假申请 → 开发经理处理 → 同意 或 不同意 → [Done]
```

程序启动时，如果 `e:\wf.txt` 已存在就从文件恢复，否则新建书签；之后每秒随机挑一个书签执行一次，用来演示从任意书签续跑。

## 怎么跑

用 Visual Studio 打开 `Codes/Spheniscidae.sln` 并运行，控制台会每秒输出当前执行的书签。想重新开始，删掉 `e:\wf.txt` 即可。

## 注意

- 持久化文件路径写死为 `e:\wf.txt`。
- 状态用 `BinaryFormatter` 序列化，这种格式已被 .NET 官方标记为不安全，只能读取自己生成的文件。
> **状态**：个人早期项目，已停止维护，代码原样保留，仅供参考。
> **许可证**：MIT，见 [LICENSE](LICENSE)。
