# 第 2 章实操回执与批改记录

本文件记录第 2 章 “操作任务单 → 实际执行回执 → 批改结论” 的完整过程。所有终端输出均已脱敏，API Key 不写入仓库。

## 一、操作任务单

### 任务 1：进入第 2 章目录并查看文件



```
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch02'
Get-ChildItem -Name
```

**命令含义：**



| 命令片段                  | 含义                  |
| --------------------- | ------------------- |
| `cd`                  | 切换终端当前目录            |
| `Get-ChildItem -Name` | 列出当前目录下的文件名，不显示详细属性 |

### 任务 2：运行 `inspect_msg.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\inspect_msg.py
```

**命令含义：**



| 命令片段                                                | 含义                                        |
| --------------------------------------------------- | ----------------------------------------- |
| `C:\Users\<your-username>\.venv\Scripts\python.exe` | 使用第 1 章已安装 AgentScope 2.0.13 的虚拟环境 Python |
| `.\inspect_msg.py`                                  | 运行消息结构检查脚本                                |

该脚本不需要 API Key，用于查看 `Msg` 字段、`name/role` 区别、assistant 消息块和 role 约束。

### 任务 3：运行 `role_rule.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\role_rule.py
```

**命令含义：**



| 命令片段             | 含义                |
| ---------------- | ----------------- |
| `.\role_rule.py` | 运行 role 块类型约束演示脚本 |

### 任务 4：运行 `assemble_msg.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\assemble_msg.py
```

**命令含义：**



| 命令片段                | 含义                     |
| ------------------- | ---------------------- |
| `.\assemble_msg.py` | 运行手工拼装 assistant 消息的脚本 |

### 任务 5：运行 `event_ids.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\event_ids.py
```

**命令含义：**



| 命令片段             | 含义                                   |
| ---------------- | ------------------------------------ |
| `.\event_ids.py` | 运行 `reply_id`、`block_id` 与流式碎片归位演示脚本 |

### 任务 6：运行 `main.py`



```
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

**命令含义：**



| 命令片段        | 含义            |
| ----------- | ------------- |
| `.\main.py` | 运行真实模型事件流演示脚本 |

该脚本会读取 `.env` 配置，调用 DeepSeek 模型，并通过 `reply_stream()` 输出事件流。

## 二、实际执行回执

### 回执 1：进入目录并列出文件



```
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch02'
PS C:\Users\<your-username>\mini-workbuddy\code\ch02> Get-ChildItem -Name
assemble_msg.py
event_ids.py
inspect_msg.py
main.py
role_rule.py
```

**批改：通过。** 第 2 章五个脚本完整存在。

### 回执 2：运行 `inspect_msg.py`

关键输出整理：



```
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



```
name='user'  role='user'  -> 发给模型得到 {'role': 'user', 'name': 'user', 'content': [{'type': 'text', 'text': '我读哪张表？'}]}
name='张三'  role='user'  -> 发给模型得到 {'role': 'user', 'name': '张三', 'content': [{'type': 'text', 'text': '我读哪张表？'}]}
```

assistant 消息包含四个块：



```
[0] thinking     ThinkingBlock(type='thinking', thinking='用户问的是文件内容，得先读一下 config...')
[1] tool_call    ToolCallBlock(type='tool_call', id='call_1', name='Read', input='...')
[2] tool_result  ToolResultBlock(type='tool_result', id='call_1', name='Read', output='...')
[3] text         TextBlock(type='text', text='数据库地址是 127.0.0.1:5432。', ...)

get_text_content() -> '数据库地址是 127.0.0.1:5432。'
```

role 约束校验：



```
构造失败。Value error, User message can only contain text blocks or data blocks.
→ 错误在本地就被拦下，不用等到请求 API 收到 400。
```

**批改：通过。** 已观察到消息字段、`name/role` 区别、多块 content 和本地 role 校验。

### 回执 3：运行 `role_rule.py`



```
构造失败。Value error, User message can only contain text blocks or data blocks.
→ 错误在本地就被拦下，不用等到请求 API 收到 400。

三个工厂函数如下。
UserMsg       role='user'      text='你好'
AssistantMsg  role='assistant' text='你好呀'
SystemMsg     role='system'    text='你是个助手'
```

**批改：通过。** 预期校验错误被脚本捕获，三个工厂函数均正确生成 role。

### 回执 4：运行 `assemble_msg.py`



```
逐个块看。
[0] thinking      ThinkingBlock(type='thinking', thinking='用户问的是文件内容，得先读一下 config...')
[1] tool_call     ToolCallBlock(type='tool_call', id='call_1', name='Read', input='{"file_path": "config.yaml"}')
[2] tool_result   ToolResultBlock(type='tool_result', id='call_1', name='Read', output='database:\n  host: 127.0.0.1\n  port: 5432', state='success')
[3] text          TextBlock(type='text', text='数据库地址是 127.0.0.1:5432。', ...)

get_text_content() -> '数据库地址是 127.0.0.1:5432。 '
```

**批改：通过。** 四个块按顺序输出，`get_text_content()` 只保留最终文本。

### 回执 5：运行 `event_ids.py`



```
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



```
如果按到达顺序直接拼接，会得到下面这样。
文件A第一行；文件B第一行；文件A第二行；文件B第二行；
→ 两块内容混在一起，A 的卡片里出现了 B 的文字。

如果按 block_id 归位，结果是这样。
block_AAAA -> 文件A第一行；文件A第二行；
block_BBBB -> 文件B第一行；文件B第二行；
→ 每块都完整且干净。
```

**批改：通过。** 已理解 `reply_id` 标识整轮回复，`block_id` 标识具体内容块，流式碎片必须按 ID 归位。

### 回执 6：运行 `main.py`



```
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

**批改：通过。** 事件流完整结束，`REPLY_END` 的 `finished_reason='completed'`，说明本轮回复正常完成。

## 三、批改结论



* 第 2 章五个脚本均已成功运行；

* 已观察 `Msg` 字段、`name/role` 区别、`content` 块列表和 role 约束；

* 已通过 `assemble_msg.py` 理解思考、工具调用、工具结果和文本块的顺序；

* 已通过 `event_ids.py` 理解 `reply_id`、`block_id` 和流式碎片归位；

* 已通过 `main.py` 观察真实模型事件流；

* 本次没有出现 API Key、网络、401、404 或模型名错误。