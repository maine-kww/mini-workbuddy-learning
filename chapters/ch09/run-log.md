# 第 9 章运行记录

本文件记录第 9 章脱敏后的终端运行过程。API Key 已隐藏，本地用户名统一替换为 `<your-username>`，`session_id` 保留原值以便对照。

## 1. 离线探针：四段各验一件事

```powershell
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch09'
PS C:\Users\<your-username>\mini-workbuddy\code\ch09> C:\Users\<your-username>\.venv\Scripts\python.exe .\probe_state.py
```

```text
--- 1. 同一个进程里两个 state，各记各的
  state a：1 条消息　id 8daaef16…
  state b：0 条消息　id a3d8cd7a…
  往 a 塞了一句话，b 里照样是 0 条

--- 2. 存下来之后，磁盘上是这个形状
  mu/buddy/8daaef1684c5417d94333d7be5fb5e92.json　1866 B
  mu/buddy/8daaef1684c5417d94333d7be5fb5e92.meta.json　236 B

--- 3. 把内存里的 state 删掉，再从文件读回来
  del 掉了，进程里已经没有这个对象
  读回一条：我的周报固定分三段：进度、问题、下周计划
  任务：['写进度', '写问题']
  消息 1 条　session_id 是不是同一个：True

--- 4. 读回的 state 里留着上一轮的进度，新开一轮会怎样
  存盘时：structured_schema 有值　cur_iter=3　activated_groups=['reporting']
  读回后：structured_schema 有值=True　cur_iter=3　activated_groups=['reporting']
  接着问一句，模型第一次被调用时：cur_iter=0　带结构化工具=否
  load() 没动这些字段，是框架在新一轮开头自己重建了 reply_context
```

运行截图：

![第9章离线探针的四段输出](screenshots/01-ch09-probe-state.png)

## 2. 新建会话

```powershell
PS C:\Users\<your-username>\mini-workbuddy\code\ch09> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

```text
会话 id：bc4ff7c857d6498887d904df278ff512（下次启动带上它就能接着聊）

>>> 你：记住：我的周报固定分三段，进度、问题、下周计划。
好的，我记住了：你的周报固定分为「进度、问题、下周计划」三段。之后帮你写周报时，我会按这个结构来组织。

>>> 你：用 TaskCreate 建三条任务，分别对应这三段。
  → TaskCreate
  → TaskCreate
  → TaskCreate
已创建三条任务：
┌────┬──────────┐
│ ID │ 任务     │
├────┼──────────┤
│ 1  │ 进度     │
│ 2  │ 问题     │
│ 3  │ 下周计划 │
└────┴──────────┘
需要我把它们标成正在进行，或者补充每段的具体内容吗？
────────────────────────────────────────────────────────────
会话列表：
  bc4ff7c8…  2026-12-25 19:49:58  消息 4　任务 3  记住：我的周报固定分三段，进度、问题、下周计划。
────────────────────────────────────────────────────────────
```

## 3. 带上 id 恢复会话

```powershell
PS C:\Users\<your-username>\mini-workbuddy\code\ch09> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py bc4ff7c857d6498887d904df278ff512
```

```text
======================================================================
恢复会话 bc4ff7c857d6498887d904df278ff512
  历史消息 4 条　摘要 0 字
  任务 3 条
======================================================================
会话 id：bc4ff7c857d6498887d904df278ff512（下次启动带上它就能接着聊）

>>> 你：记住：我的周报固定分三段，进度、问题、下周计划。
已经记着了，而且也对上了：刚才建的三条任务（进度、问题、下周计划）就是这个结构。后续写周报都按这三段来。

>>> 你：用 TaskCreate 建三条任务，分别对应这三段。
  → TaskList
这三条任务已经存在了，不需要再建。
┌────┬──────────┬────────┐
│ ID │ 任务     │ 状态   │
├────┼──────────┼────────┤
│ 1  │ 进度     │ pending│
│ 2  │ 问题     │ pending│
│ 3  │ 下周计划 │ pending│
└────┴──────────┴────────┘
如果你是想为本周周报新开一组（比如带上日期区分），我可以再建三条，命名为「进度（2026-12-25）」这类；否则就直接用这三条。
────────────────────────────────────────────────────────────
会话列表：
  bc4ff7c8…  2026-12-25 19:51:09  消息 8　任务 3  记住：我的周报固定分三段，进度、问题、下周计划。
────────────────────────────────────────────────────────────
```

运行截图：

![第9章新建会话与带上 id 恢复会话的完整过程](screenshots/02-ch09-main-new-and-resume.png)

## 4. 磁盘形状

```powershell
PS C:\Users\<your-username>\mini-workbuddy\code\ch09> Get-ChildItem -LiteralPath .\.sessions -Recurse | Select-Object Length,FullName

Length FullName
------ --------
       C:\Users\<your-username>\mini-workbuddy\code\ch09\.sessions\mu
       C:\Users\<your-username>\mini-workbuddy\code\ch09\.sessions\mu\buddy
12448  C:\Users\<your-username>\mini-workbuddy\code\ch09\.sessions\mu\buddy\bc4ff7c857d6498887d904df278ff512.json
  248  C:\Users\<your-username>\mini-workbuddy\code\ch09\.sessions\mu\buddy\bc4ff7c857d6498887d904df278ff512.meta.json
```

运行截图：

![第9章会话文件的磁盘形状](screenshots/03-ch09-sessions-disk.png)

meta 内容：

```json
{
  "session_id": "bc4ff7c857d6498887d904df278ff512",
  "title": "记住：我的周报固定分三段，进度、问题、下周计划。",
  "updated_at": "2026-12-25 19:51:09",
  "message_count": 8,
  "task_count": 3,
  "summary_len": 0
}
```

## 5. state 的顶层字段

```powershell
$f = (Get-ChildItem .\.sessions\*\*\*.json -Exclude *.meta.json | Select-Object -First 1).FullName
$j = Get-Content -LiteralPath $f -Raw -Encoding UTF8 | ConvertFrom-Json
$j.PSObject.Properties.Name
$j.tasks_context.tasks.subject
```

```text
顶层字段: session_id, summary, context, reply_context, permission_context, tool_context, tasks_context, middle_context
任务标题: 进度 / 问题 / 下周计划
上下文消息数: 8
summary 长度: 0
```

## 6. 结果分析

| 观察项 | `probe_state` | `main.py` | 结论 |
| --- | --- | --- | --- |
| 消息数 | 1 | 8 | 恢复后历史是累加的（4 → 8） |
| 任务数 | 2 | 3 | 第二个进程没有重复建任务 |
| 主体体积 | 1866 B | 12448 B | 涨幅几乎全在 `context` 的块结构 |
| meta 体积 | 236 B | 248 B | 只装索引，不装正文 |
| `summary` 长度 | 0 | 0 | 压缩还没开始 |

| 时刻 | `cur_iter` | 结构化工具 |
| --- | --- | --- |
| 存盘时 | 3 | schema 有值 |
| 刚 `load` 回来 | 3 | schema 有值 |
| 新开一轮，模型第一次被调用 | **0** | **否** |

其他几条观察：

- 两个 `AgentState()` 一创建就各自带 `session_id`，互不干扰，往一个里塞消息另一个仍是 0 条；
- `del` 掉内存对象后仍可按三个键读回，`session_id` 一致，任务列表完整；
- 恢复会话后模型先 `→ TaskList` 再回答，任务数保持 3——有记忆的模型会核查，没记忆的会重复劳动；
- 恢复会话不等于继续对话，`main.py` 会把预设的两句重放一遍，所以消息从 4 变成 8；
- 每问完一句就 `store.save` 一次，`updated_at` 也随之刷新，会话列表按它排序。
