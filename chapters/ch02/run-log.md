# 第 2 章运行记录

本文件记录第 2 章脱敏后的终端运行过程。API Key 已隐藏，本地用户名统一替换为 `<your-username>`。

## 1. 进入目录并查看文件

```powershell
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch02'
PS C:\Users\<your-username>\mini-workbuddy\code\ch02> Get-ChildItem -Name
assemble_msg.py
event_ids.py
inspect_msg.py
main.py
role_rule.py
```

运行截图：

![第2章进入目录并查看文件](screenshots/01-ch02-file-list.png)

## 2. 运行 `inspect_msg.py`

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\inspect_msg.py
```

关键输出：

```text
一、用户消息。只有 3 个字段有值，其余是自动填充或仍为 None

name              str    'user'
role              str    'user'
content           list   [TextBlock(type='text', text='用一句话说明什么是异步编程', ...)]
id                str    '3554331c371249a1ac354022658b1af4'
metadata          dict   {}
created_at        str    '2026-12-15T15:07:01.138885'
finished_at       str    '2026-12-15T15:07:01.138885'
usage             NoneType None
finished_reason   NoneType None
structured_output NoneType None
error             NoneType None
```

`name` 与 `role` 对比：

```text
name='user'  role='user'  -> 发给模型得到 {'role': 'user', 'name': 'user', 'content': [{'type': 'text', 'text': '我读哪张表？'}]}
name='张三'  role='user'  -> 发给模型得到 {'role': 'user', 'name': '张三', 'content': [{'type': 'text', 'text': '我读哪张表？'}]}
```

assistant 消息块：

```text
[0] thinking     ThinkingBlock(type='thinking', thinking='用户问的是文件内容，得先读一下 config...')
[1] tool_call    ToolCallBlock(type='tool_call', id='call_1', name='Read', input='...')
[2] tool_result  ToolResultBlock(type='tool_result', id='call_1', name='Read', output='...')
[3] text         TextBlock(type='text', text='数据库地址是 127.0.0.1:5432。', ...)

get_text_content() -> '数据库地址是 127.0.0.1:5432。'
```

role 约束：

```text
构造失败。Value error, User message can only contain text blocks or data blocks.
→ 错误在本地就被拦下，不用等到请求 API 收到 400。
```

运行截图：

![第2章 inspect_msg.py 运行结果](screenshots/02-inspect-msg.png)

## 3. 运行 `role_rule.py`

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\role_rule.py
```

输出：

```text
构造失败。Value error, User message can only contain text blocks or data blocks.
→ 错误在本地就被拦下，不用等到请求 API 收到 400。

三个工厂函数如下。
UserMsg       role='user'      text='你好'
AssistantMsg  role='assistant' text='你好呀'
SystemMsg     role='system'    text='你是个助手'
```

运行截图：

![第2章 role_rule.py 运行结果](screenshots/03-role-rule.png)

## 4. 运行 `assemble_msg.py`

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\assemble_msg.py
```

关键输出：

```text
逐个块看。
[0] thinking      ThinkingBlock(type='thinking', thinking='用户问的是文件内容，得先读一下 config...')
[1] tool_call     ToolCallBlock(type='tool_call', id='call_1', name='Read', input='{"file_path": "config.yaml"}')
[2] tool_result   ToolResultBlock(type='tool_result', id='call_1', name='Read', output='database:\n  host: 127.0.0.1\n  port: 5432', state='success')
[3] text          TextBlock(type='text', text='数据库地址是 127.0.0.1:5432。', ...)

get_text_content() -> '数据库地址是 127.0.0.1:5432。 '
```

运行截图：

![第2章 assemble_msg.py 运行结果](screenshots/04-assemble-msg.png)

## 5. 运行 `event_ids.py`

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\event_ids.py
```

输出：

```text
一、事件上的 id。reply_id 一轮一个，block_id 一块一个

REPLY_START          reply_id=reply_0001 block_id=-
TEXT_BLOCK_START     reply_id=reply_0001 block_id=block_AAAA
TEXT_BLOCK_DELTA     reply_id=reply_0001 block_id=block_AAAA delta='先读文件'
TEXT_BLOCK_END       reply_id=reply_0001 block_id=block_AAAA
TEXT_BLOCK_START     reply_id=reply_0001 block_id=block_BBBB
TEXT_BLOCK_DELTA     reply_id=reply_0001 block_id=block_BBBB delta='地址是'
TEXT_BLOCK_DELTA     reply_id=reply_0001 block_id=block_BBBB delta='127.0.0.1'
TEXT_BLOCK_END       reply_id=reply_0001 block_id=block_BBBB
```

交错碎片对比：

```text
如果按到达顺序直接拼接，会得到下面这样。
文件A第一行；文件B第一行；文件A第二行；文件B第二行；
→ 两块内容混在一起，A 的卡片里出现了 B 的文字。

如果按 block_id 归位，结果是这样。
block_AAAA -> 文件A第一行；文件A第二行；
block_BBBB -> 文件B第一行；文件B第二行；
→ 每块都完整且干净。
```

运行截图：

![第2章 event_ids.py 运行结果](screenshots/05-event-ids.png)

## 6. 运行 `main.py`

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

输出：

```text
事件流开始
==============================================================
[00] REPLY_START
[01] HINT_BLOCK
[02] MODEL_CALL_START
[03] TEXT_BLOCK_START
[04] TEXT_BLOCK_DELTA  delta='异步'
[05] TEXT_BLOCK_DELTA  delta='编程'
[06] TEXT_BLOCK_DELTA  delta='就是'
[07] TEXT_BLOCK_DELTA  delta='让'
[08] TEXT_BLOCK_DELTA  delta='任务'
[09] TEXT_BLOCK_DELTA  delta='在'
[10] TEXT_BLOCK_DELTA  delta='等待'
[11] TEXT_BLOCK_DELTA  delta='时'
[12] TEXT_BLOCK_DELTA  delta='先'
[13] TEXT_BLOCK_DELTA  delta='干'
[14] TEXT_BLOCK_DELTA  delta='别的'
[15] TEXT_BLOCK_DELTA  delta='，'
[16] TEXT_BLOCK_DELTA  delta='等'
[17] TEXT_BLOCK_DELTA  delta='结果'
[18] TEXT_BLOCK_DELTA  delta='好了'
[19] TEXT_BLOCK_DELTA  delta='再'
[20] TEXT_BLOCK_DELTA  delta='回来'
[21] TEXT_BLOCK_DELTA  delta='处理'
[22] TEXT_BLOCK_DELTA  delta='，'
[23] TEXT_BLOCK_DELTA  delta='而不是'
[24] TEXT_BLOCK_DELTA  delta='死'
[25] TEXT_BLOCK_DELTA  delta='等'
[26] TEXT_BLOCK_DELTA  delta='着'
[27] TEXT_BLOCK_DELTA  delta='。'
[28] TEXT_BLOCK_END
[29] MODEL_CALL_END    finished_reason='completed'
[30] REPLY_END         finished_reason='completed'
==============================================================
事件流结束
```

将 `TEXT_BLOCK_DELTA` 按顺序拼接后，模型回答大意是：

```text
异步编程就是让任务在等待时先干别的，等结果好了再回来处理，而不是死等着。
```

运行截图：

![第2章 main.py 事件流运行结果](screenshots/06-main-event-stream.png)

## 7. 结果分析

- 五个脚本均正常运行；
- `inspect_msg.py`、`role_rule.py`、`assemble_msg.py`、`event_ids.py` 不依赖真实模型 API；
- `main.py` 成功调用 DeepSeek 模型并完成事件流输出；
- `REPLY_END finished_reason='completed'` 表示本轮回复正常完成；
- 本次没有出现 401、404、模型名错误、网络超时或未处理异常。
