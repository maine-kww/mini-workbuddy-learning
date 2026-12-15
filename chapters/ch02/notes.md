# 第 2 章学习笔记：读懂一次对话（Msg / Block / Event）

## 1. 本章目标

第 1 章通过 `print(reply.get_text_content())` 只看到了最终文本，但一次 Agent 回复中还包含消息结构、思考过程、工具调用、工具结果、Token 用量和事件流等信息。

本章目标是：



1. 看清 `Msg` 的字段结构；

2. 理解 `content` 为什么是内容块列表；

3. 理解 `role` 不只是标签，而是消息身份和权限约束；

4. 区分 `reply()` 与 `reply_stream()`；

5. 理解 `reply_id`、`block_id` 在流式渲染中的作用。

## 2. 核心概念

### 2.1 `Msg` 的结构

`Msg` 是 AgentScope 最基础的消息数据结构。用户输入是一条 `Msg`，模型回复也是一条 `Msg`。

常用字段如下：



| 字段                  | 作用                               | 由谁填写       |
| ------------------- | -------------------------------- | ---------- |
| `name`              | 发送方名称，例如 `user`、`Buddy`、`张三`     | 使用者填写      |
| `role`              | 消息身份：`user`、`assistant`、`system` | 工厂函数自动补全   |
| `content`           | 消息内容块列表                          | 使用者填写或框架生成 |
| `metadata`          | 自定义附加信息                          | 偶尔使用       |
| `id`                | 消息唯一编号                           | 框架生成       |
| `created_at`        | 消息创建时间                           | 框架生成       |
| `finished_at`       | 消息完成时间                           | 框架生成       |
| `usage`             | Token 用量，主要出现在 assistant 消息中     | 框架生成       |
| `finished_reason`   | 本轮回复结束原因                         | 框架生成       |
| `structured_output` | 结构化输出结果                          | 框架生成       |
| `error`             | 错误信息                             | 框架生成       |

`UserMsg`、`AssistantMsg`、`SystemMsg` 是三个工厂函数，会自动补好对应的 `role`。

### 2.2 `content` 为什么是列表

`content` 不是一段普通字符串，而是 `list[ContentBlock]`。一次回复中可能按顺序出现多种内容块：



| 块类型               | 承载内容        | 产生者       |
| ----------------- | ----------- | --------- |
| `TextBlock`       | 纯文本         | 模型或用户     |
| `ThinkingBlock`   | 推理过程        | 模型开启思考时产生 |
| `ToolCallBlock`   | 工具名、参数、调用状态 | 模型        |
| `ToolResultBlock` | 工具执行结果      | 框架        |
| `DataBlock`       | 图片、音频、视频等数据 | 模型或用户     |
| `HintBlock`       | 框架注入的提示信息   | 框架        |

例如一次带工具调用的回复可能依次包含：



1. `ThinkingBlock`：模型判断需要先读文件；

2. `ToolCallBlock`：模型决定调用 `Read`；

3. `ToolResultBlock`：框架返回文件内容；

4. `TextBlock`：模型基于工具结果回答用户。

顺序本身就是信息。如果全部压缩成一个字符串，就无法区分正文、思考、工具调用和工具结果。

### 2.3 `role` 是对话身份，不只是标签



| `role`      | 允许包含的块                         |
| ----------- | ------------------------------ |
| `user`      | 只能包含 `TextBlock` 和 `DataBlock` |
| `system`    | 只能包含 `TextBlock`               |
| `assistant` | 可以包含全部类型                       |

因此，把 `ToolCallBlock` 直接放进 `UserMsg` 会在本地构造阶段报错：



```
Value error, User message can only contain text blocks or data blocks.
```

这不是网络错误，也不是模型 API 返回的 400，而是 AgentScope 在本地构造消息时就完成了校验。

### 2.4 `reply()` 与 `reply_stream()`



* `agent.reply(msg)`：等待整轮回复完成，返回最终消息；

* `agent.reply_stream(msg)`：以异步事件流的方式逐条返回过程事件。

`reply()` 适合只需要最终答案的命令行对话；`reply_stream()` 适合观察模型输出、工具调用、思考过程和前端流式渲染。

常见事件主线包括：



* `REPLY_START` / `REPLY_END`：一轮回复开始和结束；

* `MODEL_CALL_START` / `MODEL_CALL_END`：模型调用开始和结束；

* `TEXT_BLOCK_START` / `TEXT_BLOCK_DELTA` / `TEXT_BLOCK_END`：文本块开始、增量和结束；

* `THINKING_BLOCK_*`：思考块事件；

* `TOOL_CALL_*`：工具调用事件；

* `TOOL_RESULT_*`：工具结果事件；

* `HINT_BLOCK`：框架注入的提示事件。

### 2.5 `reply_id` 与 `block_id`



| ID             | 作用                  |
| -------------- | ------------------- |
| `reply_id`     | 标识同一轮回复，一轮回复中通常保持不变 |
| `block_id`     | 标识同一个内容块，不同块之间会切换   |
| `tool_call_id` | 配对一次工具调用和工具结果       |

如果流式输出时，碎片可能交错到达。所以前端不能只按到达顺序拼接，而要按 `block_id` 分桶归位，否则不同文本块的内容会混在一起。

## 3. 实操环境



* 操作系统：Windows PowerShell

* Python：uv 创建虚拟环境时使用 CPython 3.13.7（本机实际版本，不是课程固定版本）

* AgentScope：2.0.13

* 模型服务：DeepSeek OpenAI 兼容接口

* 模型名称：deepseek-chat

* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch02`

第 2 章复用第 1 章已经创建的虚拟环境，没有重新安装依赖。

## 4. 实操步骤

### 4.1 进入第 2 章目录并查看文件



```
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch02'
Get-ChildItem -Name
```

实际文件列表：



```
assemble_msg.py
event_ids.py
inspect_msg.py
main.py
role_rule.py
```

### 4.2 运行 `inspect_msg.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\inspect_msg.py
```

该脚本不需要 API Key，用于查看消息字段、`name/role` 区别、assistant 消息块和 role 约束。

### 4.3 运行 `role_rule.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\role_rule.py
```

该脚本验证 user 消息不能包含工具调用块，并演示 `UserMsg`、`AssistantMsg`、`SystemMsg` 三个工厂函数。

### 4.4 运行 `assemble_msg.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\assemble_msg.py
```

该脚本手工拼装一条包含思考、工具调用、工具结果和文本的 assistant 消息。

### 4.5 运行 `event_ids.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\event_ids.py
```

该脚本演示 `reply_id`、`block_id` 的作用，以及流式碎片为什么必须按 ID 归位。

### 4.6 运行 `main.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

该脚本需要读取 `.env` 中的模型配置，通过 `reply_stream()` 输出真实事件流。

## 5. 运行结果总结



1. `inspect_msg.py` 成功打印用户消息字段、`name/role` 对比、assistant 消息的四个块和 role 校验结果。

2. `role_rule.py` 成功复现 user 消息不能包含 `ToolCallBlock` 的本地校验，并打印三个工厂函数生成的 role。

3. `assemble_msg.py` 成功输出 `thinking`、`tool_call`、`tool_result`、`text` 四个块；`get_text_content()` 只保留最终文本。

4. `event_ids.py` 成功展示同一轮回复中 `reply_id` 不变、`block_id` 随内容块切换，以及按 `block_id` 分桶拼接的结果。

5. `main.py` 成功调用模型并输出事件流，最终以 `REPLY_END finished_reason='completed'` 结束。

## 6. 实际操作中的发现与问题总结

### 6.1 第 2 章不需要重新安装依赖

第 1 章已经安装 AgentScope 2.0.13 和 `python-dotenv`，第 2 章直接复用同一个虚拟环境即可。运行时继续使用虚拟环境 Python 的绝对路径，避免调用到系统 Python。

### 6.2 `inspect_msg.py` 输出较长，但属于正常现象

该脚本会依次打印四部分演示，其中 assistant 消息的 `repr` 很长。终端中出现长字符串、换行和截断符号不代表报错，重点看四个章节标题和最后是否回到 PowerShell 提示符。

### 6.3 `role_rule.py` 中的报错是预期结果

脚本故意把 `ToolCallBlock` 放入 `UserMsg`，因此出现：



```
Value error, User message can only contain text blocks or data blocks.
```

这是框架在本地构造消息时的校验，不是脚本运行失败。脚本捕获了该异常并继续执行后面的工厂函数演示。

### 6.4 `assemble_msg.py` 中的 ID 每次可能不同

输出中的 `id`、`created_at` 由框架自动生成，不同运行时间和随机值会不同。学习时应关注块类型、顺序和 `get_text_content()` 的结果，而不是复制固定 ID。

### 6.5 `main.py` 的 `delta` 是碎片，不是完整句子

事件流中的 `TEXT_BLOCK_DELTA` 每次只包含一个词、一个标点或少量字符，例如 `异步`、`编程`、`就是`。把这些 `delta` 按顺序拼接后，才得到完整回答。这也是流式输出和前端打字机效果的基础。

### 6.6 事件顺序随模型和场景变化

本次 DeepSeek 输出中没有出现 `THINKING_BLOCK_*`，主要事件顺序为：



```
REPLY_START
HINT_BLOCK
MODEL_CALL_START
TEXT_BLOCK_START
TEXT_BLOCK_DELTA ...
TEXT_BLOCK_END
MODEL_CALL_END
REPLY_END
```

如果模型开启思考或触发工具调用，中间会插入思考事件或工具事件，`MODEL_CALL_START` 也可能出现多次。因此不需要死记固定序列，应理解每类事件代表的阶段。

### 6.7 Windows PowerShell 5.1 与命令兼容性

用户终端标题显示为 Windows PowerShell 5.1，但本章使用的 `cd`、`Get-ChildItem`、绝对路径调用 Python 等命令均兼容。后续若使用 PowerShell 7，也不需要修改这些基础命令。

## 7. 验收自检



* [x] 能说明 `Msg` 的常用字段；

* [x] 能说明 `name` 与 `role` 的区别；

* [x] 能说明 `content` 为什么是块列表；

* [x] 能说明 user、system、assistant 三种 role 的块限制；

* [x] 能区分 `reply()` 与 `reply_stream()`；

* [x] 能观察真实事件流中的 `REPLY_START`、`MODEL_CALL_START`、`TEXT_BLOCK_DELTA`、`REPLY_END`；

* [x] 能说明 `reply_id` 和 `block_id` 的作用；

* [x] 五个第 2 章脚本均已运行并获得输出。

## 8. 学习心得
第 2 章让我意识到，Agent 的一次回复并不是一个简单字符串，而是一条带有结构的消息容器。模型最终说出来的文本只是其中一个 `TextBlock`，前面的思考、工具调用和工具结果都被保存在消息块或事件流中。

另一个重要收获是流式事件的意义。`reply()` 把完整过程封装起来，只返回最终消息；`reply_stream()` 则把每个阶段暴露出来，使前端可以实现打字机、思考折叠、工具卡片和状态提示。`block_id` 则保证多个内容块的碎片不会在交错到达时被错误拼接。

## 9. 参考资料



1. [mini-workbuddy 在线课程](https://datawhalechina.github.io/mini-workbuddy/)

2. [官方 GitHub 仓库](https://github.com/datawhalechina/mini-workbuddy)

3. [第 2 章：读懂一次对话](https://datawhalechina.github.io/mini-workbuddy/02-%E8%AF%BB%E6%87%82%E4%B8%80%E6%AC%A1%E5%AF%B9%E8%AF%9D.html)

4. [AgentScope 2.0 文档](https://docs.agentscope.io/zh/versions/2.0.11)

5. [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)