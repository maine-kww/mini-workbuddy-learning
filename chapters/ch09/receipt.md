# 第 9 章实操回执与批改记录

本文件记录第 9 章 "操作任务单 → 实际执行回执 → 批改结论" 的完整过程。终端输出已脱敏，本地用户名统一替换为 `<your-username>`，`session_id` 保留原值以便对照，API Key 不写入仓库。

## 一、操作任务单

### 任务 1：离线探针，四段各验一件事

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch09'
C:\Users\<your-username>\.venv\Scripts\python.exe .\probe_state.py
```

**命令含义：**

| 命令片段 | 含义 |
| --- | --- |
| `cd '...\ch09'` | 切到第 9 章目录。`STORE_ROOT = "./.sessions"` 是相对路径，以当前目录为基准 |
| `python .\probe_state.py` | 用假模型跑四段，不需要 API Key，输出确定 |

四段分别是：两个 state 各记各的 → 磁盘形状 → `del` 后读回 → 读回的中间态在新一轮会被重置。

### 任务 2：建一个新会话

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

**观察清单：** 打印出的 `会话 id`（要抄下来）、第一句有没有记住、`TaskCreate` 调了几次、会话列表怎么显示。

### 任务 3：带上 id 再启动

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py <32位会话id>
```

看开头的恢复框：历史消息几条、摘要几个字、任务几条。

### 任务 4：看磁盘形状

```powershell
Get-ChildItem -LiteralPath .\.sessions -Recurse | Select-Object Length,FullName
```

两个文件：主体和 meta。

### 任务 5：看 state 的顶层字段

```powershell
$f = (Get-ChildItem .\.sessions\*\*\*.json -Exclude *.meta.json | Select-Object -First 1).FullName
$j = Get-Content -LiteralPath $f -Raw -Encoding UTF8 | ConvertFrom-Json
$j.PSObject.Properties.Name
$j.tasks_context.tasks.subject
```

## 二、实际执行回执

### 回执 1：离线探针四段全出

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

**批改：通过，四段与课程页标注一致。**

逐段对应关系：

| 段 | 验证的事 | 证据 |
| --- | --- | --- |
| 1 | 记忆跟着 state 走 | `a` 有 1 条、`b` 是 0 条，`session_id` 各不相同 |
| 2 | 三个键 → 三层目录 | `mu/buddy/<session_id>.json`，主体 1866 B、meta 236 B |
| 3 | 删对象不影响文件 | `del` 之后仍能读回原话、两条任务，`session_id` 同一个 |
| 4 | 中间态会被重置 | 存 3 / 读回 3 / 新一轮 0 |

第 2 段那两个字节数和课程页给的一致，说明这个脚本是可复现的基准。

### 回执 2：新建会话，三条任务建成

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

**批改：通过。** 消息 4 = 两问两答；任务 3 = 三次 `TaskCreate`；标题取第一条 user 消息前 24 字，与会话列表显示一致。

### 回执 3：带上 id 恢复，历史真的接上了

```text
PS …> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py bc4ff7c857d6498887d904df278ff512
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

meta 文件可以复核这一行：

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

**批改：通过。** 消息 8、任务 3，与 meta 里的 `message_count` / `task_count` 完全一致。

真正要记的是这一条：**第二个进程里，模型没有重复建任务。** 它先 `→ TaskList` 查了一遍，看到三条已存在，回"这三条任务已经存在了，不需要再建"，还把 id 和 `pending` 状态列了出来。这是有记忆的直接证据。

对照第 8 章那次承诺要建 `data/` 却一个没建——没有 state 会失约，有 state 会核查。

另外注意：恢复之后 `main.py` **仍然把那两句重放了一遍**，这是代码写死的演示流程，不是 bug。消息 4 → 8 说明历史是累加的。

### 回执 4：磁盘形状

```text
PS …> Get-ChildItem -LiteralPath .\.sessions -Recurse | Select-Object Length,FullName

Length FullName
------ --------
       C:\Users\<your-username>\mini-workbuddy\code\ch09\.sessions\mu
       C:\Users\<your-username>\mini-workbuddy\code\ch09\.sessions\mu\buddy
12448  …\.sessions\mu\buddy\bc4ff7c857d6498887d904df278ff512.json
  248  …\.sessions\mu\buddy\bc4ff7c857d6498887d904df278ff512.meta.json
```

**批改：通过。** 三层目录、两个文件，与 2.2、2.3 讲的完全对应。主体 `12448 B`、meta `248 B`。

### 回执 5：state 的顶层字段

```text
顶层字段: session_id, summary, context, reply_context, permission_context, tool_context, tasks_context, middle_context
任务标题: 进度 / 问题 / 下周计划
上下文消息数: 8
summary 长度: 0
```

**批改：通过。** 八个顶层字段与 2.4 的分类一致；三条任务标题证明 `tasks_context` 真的落到了文件里；`summary` 长度是 0，说明压缩还没开始。

### 回执 6：体积对比

| 场景 | 消息 | 任务 | 主体 | meta |
| --- | --- | --- | --- | --- |
| `probe_state` | 1 | 2 | 1866 B | 236 B |
| `main.py` | 8 | 3 | 12448 B | 248 B |

**批改：通过。** 消息涨 7 条，体积涨 6.7 倍，涨幅几乎全在 `context` 的块结构上；meta 只多了 12 字节，因为它只记计数不装正文。

## 三、批改结论

* 四个任务全部实际执行，`probe_state` 四段输出与课程页数据一致（1866 B / 236 B）；
* 有状态的是 `AgentState`，`Agent` 只是执行壳；`session_id` 由 state 自带，一创建就有；
* 三个键 `user/agent/session` 对应三层目录，主体与 meta 分开，列表只读 meta；
* `del` 掉内存对象后仍可按三个键读回，`session_id` 一致，任务列表完整；
* `cur_iter=3` 与 `structured_schema` 原样存读，但新开一轮时框架重建 `reply_context`，模型看到 `cur_iter=0`、不带结构化工具；
* 恢复会话后模型先 `TaskList` 再回答，没有重复建任务，任务数保持 3，这是"有记忆"的直接证据；
* 恢复会话不等于继续对话，`main.py` 会把预设的两句重放一遍，消息 4 → 8；
* 体积从 1866 B 涨到 12448 B，涨幅集中在 `context`，`summary` 仍为 0，压缩留待后续章节。
