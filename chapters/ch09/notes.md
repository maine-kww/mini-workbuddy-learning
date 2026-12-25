# 第 9 章学习笔记：会话要活下去

## 1. 本章目标

第 7 章的"已记住"关窗就没了，第 8 章的方案每轮现编、上一轮的承诺下一轮不认——两章都卡在同一件事上：**进程一退，什么都留不下**。

本章要回答：

1. 要活下来的到底是什么，`Agent` 还是别的东西？
2. 一份会话在磁盘上长什么样，靠什么定位到它？
3. 读回来的状态里带着哪些"上一轮的进度"，哪些该留、哪些该丢？

## 2. 核心概念

### 2.1 有状态的是 `AgentState`，不是 `Agent`

这是个容易搞混的地方。`Agent` 更像一个执行壳：名字、系统提示、模型、工具都是配置，跑一轮对话产生的东西不在这儿。

真正记录对话的是 `AgentState`，它挂在 `agent.state` 上。同一套 `Agent` 配置换一份 `state`，就是另一段对话；反过来，把 `state` 存下来再读回去，就能接着上一段说。

所以"记住"这件事要做的只有一步：**把 `agent.state` 序列化**。

### 2.2 三个键，三层目录

定位一份会话要三个键：

```text
<store_root>/<user_id>/<agent_id>/<session_id>.json
```

实测路径：

```text
code\ch09\.sessions\mu\buddy\bc4ff7c857d6498887d904df278ff512.json
```

* `user_id`：生产环境里来自登录态，本章写死 `mu`；
* `agent_id`：智能体编号，本章写死 `buddy`；
* `session_id`：一份对话的 id，新建时由框架生成，32 位十六进制。

三层目录的意义是**天然隔离**：同一个用户可以有多个智能体，同一个智能体可以有多段会话，互相不会覆盖。

### 2.3 存是 JSON 字符串，读是对象

```python
# 存
store.save(user_id, agent_id, agent.state)

# 读
state = store.load(user_id, agent_id, session_id)
```

`store.py` 里对应的两步是 `model_dump_json(indent=2)` 和 `AgentState.model_validate_json(...)`：一头把对象压成字符串，一头把字符串还原成对象。两头必须对上，多一个字段少一个字段都会在 `validate` 时炸出来。

同时还会写一份 `<session_id>.meta.json`，只放索引字段（`session_id` / `title` / `updated_at` / `message_count` / `task_count` / `summary_len`）。会话列表只读 meta，不用把每个会话的主体都加载进内存。

### 2.4 一份 state 里装了什么

实测读出来的顶层字段：

```text
session_id, summary, context, reply_context, permission_context,
tool_context, tasks_context, middle_context
```

按用途分三类：

| 类别 | 字段 | 要不要留住 |
| --- | --- | --- |
| 对话本身 | `context`、`tasks_context`、`summary` | 必须留 |
| 权限与工具状态 | `permission_context`、`tool_context` | 留着有用（见 2.5） |
| 单轮中间态 | `reply_context`、`middle_context` | 留着，但会被框架重置（见 2.6） |

### 2.5 `reply_context` 别急着清

第 7 章有一轮停在"等用户确认"上，如果那份 `reply_context` 被清掉，这次续不上——模型不知道还有一道确认没答。

课程页把这条单独拎出来讲，实操时的结论也一样：**读回来之后原样交给 `Agent(state=...)` 就行**，不要手动 `clean` 掉 `reply_context` 和 `tool_context`。

顺带一个相关的好处：第 7 章那种"已记住：今后 Write 直接放行"的规则也在 `permission_context` 里，随 state 一起存下来，下次恢复会话时还能生效——正好补上第 7 章那个"关窗就忘"的坑。

### 2.6 中间态会被框架自己重置

这是本章最容易看漏的一处，`probe_state.py` 第 4 段专门演了一遍：

```text
存盘时：structured_schema 有值　cur_iter=3　activated_groups=['reporting']
读回后：structured_schema 有值=True　cur_iter=3　activated_groups=['reporting']
接着问一句，模型第一次被调用时：cur_iter=0　带结构化工具=否
load() 没动这些字段，是框架在新一轮开头自己重建了 reply_context
```

结论有两层：

* `load()` 什么都不改，存什么读回来就是什么，字段一个不少；
* 但**新开一轮时框架会重建 `reply_context`**，所以第 8 章那个只有一轮生命的 `GenerateStructuredOutput` 不会因为历史里存着 schema 就复活，`cur_iter` 也不会从 3 接着数。

换句话说：该留的留住了，该重置的框架会重置，你不用手动管这些中间态。

### 2.7 为什么必须每轮存一次

`main.py` 里每问完一句就 `store.save` 一次，不是等程序结束再存。

理由很直接：程序可能不是"正常结束"的——崩溃、Ctrl+C、断电都不会给你收尾的机会。只在退出时存，等于把整段对话的存活押在一次干净退出上。

另一个理由是 `updated_at`：会话列表要按最近活跃排序，靠的就是每次保存时刷新的这个时间。

### 2.8 体积会涨，所以才需要摘要和 `meta`

实测对比：

| 场景 | 主体 | meta |
| --- | --- | --- |
| `probe_state`：1 条消息 + 2 条任务 | 1866 B | 236 B |
| `main.py`：8 条消息 + 3 条任务 | 12448 B | 248 B |

消息从 1 条到 8 条，体积涨了六倍多，因为 `context` 里每条消息都带着完整的块结构（thinking、tool_call、tool_result、text 各占一块）。而会话列表只需要标题和计数，所以单独放一个两百多字节的 meta。

`summary` 这一章还是空的（长度 0），它是后面处理"对话越来越长"的预留位置。

## 3. 实操环境

* 操作系统：Windows（PowerShell）
* Python：`C:\Users\<your-username>\.venv\Scripts\python.exe`（uv 创建，CPython 3.13.7）
* AgentScope：2.0.13
* 模型服务：DeepSeek OpenAI 兼容接口
* 模型名称：`deepseek-chat`
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch09`
* 工作区目录：`code\ch09\sandbox`
* 会话目录：`code\ch09\.sessions`

`probe_state.py` 用假模型，不需要 API Key；`main.py` 需要 Key。

## 4. 实操步骤

### 4.1 离线探针

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch09'
C:\Users\<your-username>\.venv\Scripts\python.exe .\probe_state.py
```

四段，由浅入深，全程不联网。脚本跑完会自己删掉 `sandbox\_probe_sessions`。

### 4.2 建一个新会话

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

记下打印出来的 `会话 id`，后面要用。

### 4.3 带上 id 再启动

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py <上一步的32位id>
```

### 4.4 看磁盘形状

```powershell
Get-ChildItem -LiteralPath .\.sessions -Recurse | Select-Object Length,FullName
```

## 5. 运行结果总结

1. `probe_state` 第 1 段：`state a` 有 1 条消息、`state b` 有 0 条，两个 `session_id` 不同（`8daaef16…` 与 `a3d8cd7a…`）。
2. 第 2 段：磁盘上出现 `mu/buddy/8daaef1684c5417d94333d7be5fb5e92.json`（1866 B）与同名 `.meta.json`（236 B）。
3. 第 3 段：`del` 掉内存对象之后，仍能读回那句话、两条任务、`session_id` 一致。
4. 第 4 段：`cur_iter=3` 与 `structured_schema` 原样读回，但新开一轮时模型看到 `cur_iter=0`、不带结构化工具。
5. `main.py` 新建会话 `bc4ff7c857d6498887d904df278ff512`，第一句记住周报三段，第二句 `→ TaskCreate` 三次建出三条任务，会话列表显示 `消息 4　任务 3`。
6. 带上 id 重跑，恢复框显示 `历史消息 4 条　摘要 0 字　任务 3 条`。
7. 第二句重跑时模型**没有重复建任务**，而是先 `→ TaskList`，发现已存在，回"这三条任务已经存在了，不需要再建"。
8. 最终 `消息 8　任务 3`，文件 `12448 B`，meta `248 B`。

## 6. 实际操作中的发现与问题总结

### 6.1 两个 state 各记各的，`session_id` 一开始就有

第 1 段里 `AgentState()` 一创建就带着自己的 `session_id`，两个实例互不干扰。往 `a` 里塞一句话，`b` 里还是 0 条。

这说明"会话"不是外部赋给它的标签，而是 state 自带的身份。`main.py` 里那句"不指定 session_id 则新建"，实际就是从新 state 里取它自己的 id。

### 6.2 1866 / 236 与课程页对得上

`probe_state` 是确定性脚本，1 条消息 + 2 条任务的落地体积是 1866 字节、meta 236 字节，和课程页给的数据一致。

这个数字可以当基准：以后自己写存储，同样内容压出来差太多，就说明多存了不该存的东西。

### 6.3 `del` 之后还能读回来

```text
del 掉了，进程里已经没有这个对象
读回一条：我的周报固定分三段：进度、问题、下周计划
任务：['写进度', '写问题']
消息 1 条　session_id 是不是同一个：True
```

`del` 只删了内存里的引用，磁盘上的文件还在，`load` 按三个键找回来就是同一份。这就是"记忆跟着文件走，不跟着对象走"。

### 6.4 中间态的落差：存 3、读回 3、新一轮 0

第 4 段的输出分三行，正好对应三个时刻：

| 时刻 | `cur_iter` | 结构化工具 |
| --- | --- | --- |
| 存盘时 | 3 | schema 有值 |
| 刚 `load` 回来 | 3 | schema 有值 |
| 新开一轮，模型第一次被调用 | **0** | **否** |

前两行说明 `load` 是忠实还原，第三行说明框架在 `reply` 开头重建了 `reply_context`。所以"存了 schema 会让结构化工具复活"这个担心不成立，反过来"`cur_iter` 会从 3 接着数"也不成立。

### 6.5 恢复会话之后，模型的行为变了

这是全章最有说服力的一条对照：

| | 第一个进程 | 带上 id 的第二个进程 |
| --- | --- | --- |
| 收到"用 TaskCreate 建三条任务" | 直接 `→ TaskCreate` 三次 | 先 `→ TaskList`，发现已有，回"不需要再建" |
| 消息数 | 4 | 8 |
| 任务数 | 3 | **3**（没有翻倍） |

它知道任务已经存在，不是因为它懒，而是因为它读到了 `tasks_context`，连任务 id 和 `pending` 状态都念出来了。

对照第 8 章那次"承诺要建 `data/` 却一个没建"：**没有 state 的模型会失约，有 state 的模型会核查。** 同一个模型、同一句指令，区别只在于有没有把上一轮的现场带过来。

### 6.6 恢复会话不等于继续对话

`main.py` 带上 id 之后，打完恢复框，**仍然把那两句 `chat_once` 又执行了一遍**。

这是代码写死的流程，不是 bug：它的目的是演示"恢复之后上下文真的接上了"，所以故意重放同样的两句。生产环境当然不会这样——恢复会话之后应该等用户输入。

从数据上看得很清楚：消息 4 → 8，说明历史是累加的；任务 3 → 3，说明模型有记忆，没有重复劳动。

### 6.7 体积涨了六倍多，`summary` 还是 0

`1866 → 12448`，涨的部分几乎全在 `context`：8 条消息，每条都带完整块结构。

`summary` 长度是 0，说明这一章还没开始做压缩。这给了一个很具体的预期：会话一直聊下去，主体文件会一直涨，迟早需要"把老消息压成一段摘要、只留最近几条"。

### 6.8 meta 是索引，不装正文

meta 只有 248 字节，装着 `session_id`、`title`、`updated_at`、`message_count`、`task_count`、`summary_len`。`title` 取第一条 user 消息的前 24 字，所以会话列表里显示的是"记住：我的周报固定分三段，进度、问题、下周计划"。

会话列表只读 meta，等于把"列出所有会话"和"加载某一份会话"彻底分开——列表页永远不会因为某个会话特别长而变慢。

## 7. 验收自检

* [x] 能说清"有状态的是 `AgentState` 不是 `Agent`"，并能解释换 state 等于换对话；
* [x] 能说出三个键和三层目录的对应关系；
* [x] 能说出存用哪个方法、读用哪个方法，以及两头为什么要对齐；
* [x] 能列出一份 state 的顶层字段，并按"必须留 / 留着有用 / 会被重置"分类；
* [x] 能解释为什么恢复时不要手动清 `reply_context`；
* [x] 能用 `cur_iter` 的例子说明"存进去的"和"新一轮看到的"不是一回事；
* [x] 能说明为什么每轮都要存一次，而不是退出时存；
* [x] 能解释 meta 文件的作用，以及为什么列表不读主体；
* [x] 能举出"恢复之后模型行为改变"的具体证据。

## 8. 学习心得

这一章把我前两章攒下的两个疑问一次解掉了。第 7 章那句"已记住"关窗就失效，第 8 章那些承诺转头不认，原因不是模型不靠谱，而是我把"记忆"这件事想当然了——它根本不在模型身上，也不在 `Agent` 身上，而在 `agent.state` 这个可以存成 JSON 的对象里。存下来它就在，不存它就永远只活一次。

第二个收获是"恢复"和"继续"不是一回事。带上 id 启动，程序能读出四条历史消息、三条任务，但它照样把那两句重放了一遍。这说明恢复只是把现场搬回来，接下来做什么仍然要人来定。

第三个是那个落差：`cur_iter` 存进去是 3，读回来也是 3，可新一轮模型看到的是 0。中间什么都没丢，是框架主动重置了。这让我意识到"存全"和"用对"是两件事，前者是存储的责任，后者是框架的责任，分清楚了才不会瞎折腾。

## 9. 参考资料

1. [mini-workbuddy 在线课程](https://datawhalechina.github.io/mini-workbuddy/)

2. [官方 GitHub 仓库](https://github.com/datawhalechina/mini-workbuddy)

3. [第 9 章：会话要活下去](https://datawhalechina.github.io/mini-workbuddy/09-%E4%BC%9A%E8%AF%9D%E8%A6%81%E6%B4%BB%E4%B8%8B%E5%8E%BB.html)

4. [AgentScope 2.0 文档](https://docs.agentscope.io/zh/versions/2.0.11)

5. [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)
