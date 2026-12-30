# 第 14 章学习笔记：毕业设计

## 1. 本章目标

前 13 章一层一层搭起来的六件事，本章不再写新功能，而是**用一个脚本把它们逐项验一遍**：

1. 对话通路
2. 工具落地
3. 权限拦截
4. 中断
5. 状态往返
6. 记账

`ch14` 只有一个文件：`checkup.py`。跑完六项全过，等于前面所有章节的结论都还成立。

## 2. 核心概念

### 2.1 自检脚本 = 可执行的验收清单

`checkup.py` 不依赖界面、不依赖浏览器，直接 import `ch12` 的 app、`ch13` 的 `UsageLog`，构造六个会话逐个断言。

```python
CHECKS = [
    ("对话", check_dialog),
    ("工具", check_tool),
    ("拒绝", check_deny),
    ("中断", check_interrupt),
    ("状态", check_state),
    ("记账", check_usage),
]
```

每一项返回一句人话（`"... 字节"`、`"... 条消息"`），断言失败则抛异常、打印 `✗` 和原因。**断言写的是因果**，不是"看起来像对"：

* 工具那项先 `TARGET.unlink(missing_ok=True)` 再跑，然后 `assert TARGET.exists()`——文件是这一轮写出来的
* 拒绝那项同样先删，然后 `assert not TARGET.exists()`——拒绝了确实没写
* 中断那项断言 `finished_reason == "interrupted"` 且 `len(context) >= 1`——停住了，上下文没被清空
* 状态那项 `len(restored.context) == before`——序列化再读回来，消息数不变
* 记账那项 `models[-1]["cost"] > 0` 且 `summary["input_tokens"] == models[-1]["input_tokens"]`——账能对上

### 2.2 默认就是假模型，不需要 key

```python
REAL = "--real" in sys.argv
if not REAL:
    os.environ["MOCK"] = "1"
    os.environ.setdefault("MOCK_DELAY", "0.02")
```

不带参数跑是 `MOCK=1`，2 秒内出结果；带 `--real` 才走真模型（需要 `.env` 里的 key）。设计上把"验收"和"真调用"分开，谁都能跑，跑得也快。

### 2.3 三项最容易"假过"的地方

| 项 | 假过的写法 | 真过的写法 |
|---|---|---|
| 工具落地 | 文件本来就在，看着有就算 | 先删，跑完再 assert 存在 |
| 拒绝 | 只看有没有报错 | 先删，跑完 assert 不存在 |
| 记账 | 只看文件非空 | 断言 `cost > 0` 且 summary 与明细一致 |

"先删除再断言存在"是这一章最值钱的两行代码。第 10 章吃过一次亏：文件内容对、字节数对，只有时间戳是旧的。

### 2.4 中断那项的技巧：`while not task.done()`

```python
assert session.task is not None and not session.task.done(), "任务已经先结束了"
```

`MOCK_DELAY=0.02` 让一轮拖到几百毫秒，脚本在 `task.done()` 为假的时候才动手。这样"中断"砍的一定是跑动中的任务，而不是跑完之后补的一刀。

### 2.5 状态往返验证的是"序列化"不是"内存"

```python
before = len(session.agent.state.context)
restored = agent_state_from_json(session.agent.state.to_json())
assert len(restored.context) == before
assert restored.permission_context.mode == session.agent.state.permission_context.mode
```

只比消息条数不够，还要比权限模式——第 12 章"一直允许"写入的规则如果丢了，恢复出来的会话会重新开始问。

## 3. 实操环境

* 系统：Windows，PowerShell 7
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch14`
* 唯一文件：`checkup.py`
* 依赖：`ch12`（app / sandbox）、`ch13`（`UsageLog`）
* 账本：`code\ch14\logs\checkup.jsonl`
* Python：`C:\Users\<your-username>\.venv\Scripts\python.exe`

## 4. 实操步骤

### 4.1 直接跑

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch14'
C:\Users\<your-username>\.venv\Scripts\python.exe .\checkup.py
```

### 4.2 想跑真模型

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\checkup.py --real
```

需要 `code\.env` 里有 key。本章实测只跑了假模型那一遍。

## 5. 运行结果总结

```
模式：假模型（MOCK=1）
工作目录：C:\Users\<your-username>\Doubao\chats\2026-12-15\new-chat
------------------------------------------------------------------------
  1/6  对话    ✓  21 帧，180/3 tok
  2/6  工具    ✓  ...\ch12\sandbox\notes.md 41 字节
  3/6  拒绝    ✓  拒绝生效，文件未创建
  4/6  中断    ✓  停在 5 帧，上下文保留 2 条
  5/6  状态    ✓  1805 字节 / 2 条消息
  6/6  记账    ✓  1 行，180 tok，¥0.000384
------------------------------------------------------------------------
六项全过。
```

逐项读法：

| 项 | 数字 | 说明 |
|---|---|---|
| 对话 | 21 帧、180/3 tok | 第 10 章的帧结构与第 13 章的用量字段同时成立 |
| 工具 | 41 字节 | 与第 12 章允许一次写出的 `notes.md` 大小一致 |
| 拒绝 | 文件未创建 | 第 12 章 `denied` 路径可复现 |
| 中断 | 5 帧、2 条上下文 | 停在跑动中，`interrupted` 且上下文没清 |
| 状态 | 1805 字节 / 2 条 | 序列化往返后消息数不变 |
| 记账 | 1 行、¥0.000384 | 180 token 按 2 元/百万算正好 0.00036 + 少量输出 |

## 6. 实际操作中的发现与问题总结

### 6.1 工作目录会打印出来，别忽略

`checkup.py` 第二行打印 `pathlib.Path.cwd()`。实测是在 `chats\2026-12-15\new-chat` 下跑的，不在 `ch14`。因为脚本里所有路径都用 `HERE / ...` 绝对定位，所以能跑通；但**你自己写的脚本如果用了相对路径，就会在这里翻车**。

判据：打印出来的目录不是 `ch14`，而六项仍然全过，说明脚本对路径是健壮的。

### 6.2 六项过了不等于 `--real` 也过

假模型不消耗网络、不消耗 token、不会限流。`--real` 会真的打一次 API，可能要等几秒、可能 429、可能因为 key 失效直接失败。本章没跑 `--real`，所以要明确写"未验证真模型模式"，不能默认它也过。

### 6.3 自检脚本本身也是代码，也会过时

`TARGET = ch12.SANDBOX / "notes.md"`，`LOG = HERE / "logs" / "checkup.jsonl"`。如果之后改了 `ch12` 的沙箱路径或文件名，第 2 项会先失败——那说明"接口变了"，不是"检查器坏了"。这类失败是有价值的信号。

### 6.4 每项都先删目标文件

`check_tool` 与 `check_deny` 开头都是 `TARGET.unlink(missing_ok=True)`。不删的话，第 3 项（拒绝）会永远失败——因为第 2 项刚把文件写出来。**顺序敏感**是这类脚本的共同坑：第 2 项和第 3 项共用一个目标文件，必须各自清理现场。

## 7. 验收自检

| # | 检查项 | 结果 |
|---|---|---|
| 1 | `checkup.py` 单文件可跑，无需额外依赖 | ✓ |
| 2 | 默认 `MOCK=1`，不碰网络与 key | ✓ |
| 3 | 六项全过，每项给出可读数字 | ✓ |
| 4 | 工具项与拒绝项都"先删再断言"，顺序敏感已处理 | ✓ |
| 5 | 中断项确认砍的是跑动中的任务 | ✓ |
| 6 | 状态项比消息数与权限模式 | ✓ |
| 7 | 记账项 cost > 0 且 summary 与明细一致 | ✓ |
| 8 | 未跑 `--real`，已在记录中注明 | ✓ |

## 8. 学习心得

到这一章才看明白，"毕业设计"不是再写一个新功能，而是把前面十三章的结论变成**可以重复执行**的断言。功能谁都能加，能证明"它还是对的"才是工程能力。

最有用的一句话是"先删再断言存在"。前面几章反复吃过"文件看起来对"的亏，`unlink` 之后再 `assert exists` 就再也骗不了人。同理，拒绝项断言"不存在"、记账项断言"cost > 0"，都是把"看起来没问题"换成"不成立就报错"。

另外，自检脚本的失败信息要写成"对着这一行去翻哪一章"——它不只是给自己看的，也是给三天后的自己看的。

## 9. 参考资料

* 课程页：<https://datawhalechina.github.io/mini-workbuddy/14-%E6%AF%95%E4%B8%9A%E8%AE%BE%E8%AE%A1.html>
* 官方仓库：<https://github.com/datawhalechina/mini-workbuddy>
* 课程代码：`code/ch14/checkup.py`
* 课程首页：<https://datawhalechina.github.io/mini-workbuddy/>
* Python `assert` 与测试断言的取舍：<https://docs.python.org/3/reference/simple_stmts.html#the-assert-statement>
