# 第 3 章实操回执与批改记录

本文件记录第 3 章 "操作任务单 → 实际执行回执 → 批改结论" 的完整过程。终端输出已脱敏，本地用户名统一替换为 `<your-username>`，API Key 不写入仓库。

## 一、操作任务单

### 任务 1：进入第 3 章目录并查看文件



```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch03'
Get-ChildItem -Name
```

**命令含义：**



| 命令片段                  | 含义                  |
| --------------------- | ------------------- |
| `cd '...'`            | 切换终端当前目录到第 3 章代码目录  |
| `Get-ChildItem -Name` | 只列出文件名，不显示大小和修改时间   |

### 任务 2：运行 `schema_demo.py`



```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\schema_demo.py
```

**命令含义：**



| 命令片段                                                | 含义                                        |
| --------------------------------------------------- | ----------------------------------------- |
| `C:\Users\<your-username>\.venv\Scripts\python.exe` | 使用第 1 章已安装 AgentScope 2.0.13 的虚拟环境 Python |
| `.\schema_demo.py`                                  | 运行"函数变工具说明书"演示脚本                          |

该脚本不需要 API Key，不调用模型，只把函数翻译成 JSON Schema 并打印两个反例。

### 任务 3：运行 `list_tools.py`



```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\list_tools.py
```

**命令含义：**



| 命令片段               | 含义                        |
| ------------------ | ------------------------- |
| `.\list_tools.py`  | 运行工具清单演示脚本，装配 5 个工具并打印 schema |

### 任务 4：确认 `.env` 仍在位



```powershell
Test-Path 'C:\Users\<your-username>\mini-workbuddy\code\.env'
```

**命令含义：**



| 命令片段                | 含义                |
| ------------------- | ----------------- |
| `Test-Path '...'`   | 只判断路径是否存在，输出 `True` 或 `False` |

### 任务 5：运行 `main.py`



```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

**命令含义：**



| 命令片段            | 含义                              |
| --------------- | ------------------------------- |
| `.\main.py`     | 运行第 3 章完整 Agent：装配 5 个工具、连模型、连问三句话 |

该脚本会读取 `.env`，调用 DeepSeek 模型，三问依次触发 `get_current_time`、`count_text`、`Write` + `Bash`。第三问会在 `code\ch03` 下真实生成并执行 `fizz.py`。

**风险提示：** 脚本内设置了 `PermissionMode.BYPASS`，工具调用全程不做权限确认。三问内容写死在代码里、不接收用户输入，因此不会被执行任意指令，但重跑前需注意已存在的 `fizz.py` 会触发"先读后写"拦截。

### 任务 6：确认 `fizz.py` 已生成



```powershell
Get-ChildItem -Name
```

## 二、实际执行回执

### 回执 1：进入目录并列出文件



```text
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch03'
PS C:\Users\<your-username>\mini-workbuddy\code\ch03> Get-ChildItem -Name
list_tools.py
main.py
schema_demo.py
```

**批改：通过。** 第 3 章三个脚本完整存在，文件名与课程页面一致。

### 回执 2：运行 `schema_demo.py`

关键输出整理：



```text
一、完整写法，函数名 / docstring / 类型注解 / Args 说明
{
  "type": "function",
  "function": {
    "name": "count_text",
    "description": "统计一段文本的字符数、中文字数与行数。",
    "parameters": {
      "properties": {
        "text": {
          "description": "需要统计的文本内容。",
          "type": "string"
        }
      },
      "required": ["text"],
      "type": "object"
    }
  }
}

逐字段对照
  函数名 count_text        -> name        = count_text
  docstring 摘要段         -> description = 统计一段文本的字符数、中文字数与行数。
  类型注解 text: str       -> type        = string
  Args 下的说明            -> description = 需要统计的文本内容。
  有默认值吗？没有         -> required    = ['text']
```

反例部分：



```text
二、反例，同样的逻辑，schema 缺了关键信息

反例 1，函数没有类型注解
{
  "properties": {
    "text": {}
  },
  "required": ["text"],
  "type": "object"
}
  → text 只剩一个空对象 {}，没有 type、没有说明。
    模型知道有个叫 text 的参数，但不知道它该填字符串还是数字。

反例 2，docstring 只写了「统计文本。」
  description = 统计文本。
  → 模型无法判断什么时候该用它，统计字数？词频？行数？

结论是，schema 不是框架的魔法，它只是把你写的注释和注解原样翻译过去。
      注释写得含糊，模型看到的世界就含糊。
```

**批改：通过。** 完整写法的五项映射全部对上；反例 1 的 `text` 塌成 `{}` 而 `required` 仍保留 `text`，正是 3.6 节错误 1 的现象；反例 2 的 `description` 只剩四个字，正是错误 2 的现象。

### 回执 3：运行 `list_tools.py`



```text
模型能看到的工具清单
· get_current_time
  描述：获取当前的日期和时间。
  参数：无
· count_text
  描述：统计一段文本的字符数、中文字数与行数。
  参数：['text']
· Read
  描述：Reads a file from the local filesystem. You can access any file directly by using this tool.
  参数：['file_path', 'offset', 'limit', 'pages']
· Write
  描述：Writes a file to the local filesystem.
  参数：['file_path', 'content']
· Bash
  描述：Executes a bash command and returns its output.
  参数：['command', 'description', 'timeout']

原始 JSON Schema（只展示第一个工具）
{
  "type": "function",
  "function": {
    "name": "get_current_time",
    "description": "获取当前的日期和时间。\n当用户询问\"现在几点\"\"今天几号\"\"星期几\"这类问题时使用本工具。\n你无法感知真实时间，遇到时间问题必须调用本工具，不要凭记忆回答。",
    "parameters": {
      "properties": {},
      "type": "object"
    }
  }
}

模型的选择空间共 5 个工具。
工具越多，挑错的概率越高——不是越多越好，而是越清晰越好。
```

**批改：通过。** 五个工具、参数数量、描述全部与课程页面一致。两个关键点都观察到了：

* 摘要里 `get_current_time` 只显示首行，原始 JSON 里是完整三行（因为它没有 `Args:`，整段 docstring 都进 `description`）；

* `count_text` 因为有 `Args:`，`description` 只剩摘要一行，参数说明被拆给了 `text`。

### 回执 4：确认 `.env` 仍在位



```text
PS C:\Users\<your-username>\mini-workbuddy\code\ch03> Test-Path 'C:\Users\<your-username>\mini-workbuddy\code\.env'
True
```

**批改：通过。** 第 1 章配置的模型凭据仍在，`main.py` 可以直接使用。

### 回执 5：运行 `main.py`

工具清单部分与前一步一致，以下是三问三答：



```text
[你] 现在几点？今天星期几？
[Buddy] 现在是 14:12，星期五。

[你] 帮我数一下这句话有多少字，今天天气不错，适合写代码。
[Buddy] 这句话共有 13 个字符，其中中文 11 个字，标点符号 2 个。

[你] 把 1 到 20 的 FizzBuzz 写成 fizz.py，然后用 python fizz.py 跑一遍，把标准输出原样贴给我。
[Buddy] fizz.py 已生成并运行，标准输出原样如下：

1
2
Fizz
4
Buzz
Fizz
7
8
Fizz
Buzz
11
Fizz
13
14
FizzBuzz
16
17
Fizz
19
Buzz
```

**批改：通过。** 三问都发生了真实的工具调用：

* 第一问的时间由 `get_current_time` 返回，与终端实际运行时间（14:14 左右）吻合，运行当天确为星期五，没有出现第 1 章那种凭记忆编时间的情况；

* 第二问的字数由 `count_text` 返回，工具原话是"总字符数 13，其中中文 11 个字，共 1 行"，模型答成"13 个字符，中文 11 个字，标点符号 2 个"，数字对得上，但丢掉了"共 1 行"、自行补了标点统计，属于模型改写，不影响结论；

* 第三问走了三轮循环：`Write` 写文件 → `Bash` 跑命令 → 模型看到输出后组织答复，1 到 20 的 FizzBuzz 全部正确。

### 回执 6：确认 `fizz.py` 已生成



```text
PS C:\Users\<your-username>\mini-workbuddy\code\ch03> Get-ChildItem -Name
fizz.py
list_tools.py
main.py
schema_demo.py
```

**批改：通过。** 目录里比任务 1 时多出 `fizz.py`，且排在第一位（按字母序 `f` 在 `l`、`m`、`s` 之前）。这就是"模型写文件真的落到了磁盘上"的直接证据，而不只是它在对话里说"已生成"。

补充核对文件属性（完整目录列表，不加 `-Name`）：



```text
Name           Length LastWriteTime
----           ------ -------------
fizz.py           182 2026/12/18 14:13:36
list_tools.py    3153 2026/12/15 13:36:31
main.py          5120 2026/12/15 13:36:31
schema_demo.py   3463 2026/12/15 13:36:31
```

文件大小为 182 字节，修改时间 14:13:36，与 `main.py` 的运行时间吻合；另外三个脚本的时间仍是课程仓库克隆时的时间，说明只有 `fizz.py` 是新写入的。

文件内容：



```python
for i in range(1, 21):
    if i % 15 == 0:
        print("FizzBuzz")
    elif i % 3 == 0:
        print("Fizz")
    elif i % 5 == 0:
        print("Buzz")
    else:
        print(i)
```

**批改：通过。** 文件确实落到了 `code\ch03` 下，创建时间与运行时间一致；模型选择先判断 `% 15` 的写法，逻辑正确，输出与标准 FizzBuzz 一致。

## 三、批改结论



* 第 3 章三个脚本均已成功运行；

* 已通过 `schema_demo.py` 看清函数名、docstring、类型注解、`Args` 说明到 JSON Schema 的四项映射，以及两类写坏后的表现；

* 已通过 `list_tools.py` 看清 5 个工具的描述、参数，以及"摘要只截首行、原始 JSON 才是全文"的差别；

* 已通过 `main.py` 观察三次真实工具调用，其中第三问完整走完 `Write` → `Bash` → 总结三轮循环；

* 已确认 `fizz.py` 真实生成在磁盘上并可执行；

* 本次没有出现 API Key、网络、401、404 或模型名错误。
