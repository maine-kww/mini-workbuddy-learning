# 第 3 章运行记录

本文件记录第 3 章脱敏后的终端运行过程。API Key 已隐藏，本地用户名统一替换为 `<your-username>`。

## 1. 进入目录并查看文件

```powershell
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch03'
PS C:\Users\<your-username>\mini-workbuddy\code\ch03> Get-ChildItem -Name
list_tools.py
main.py
schema_demo.py
```

运行截图：

![第3章进入目录并查看文件](screenshots/01-ch03-file-list.png)

## 2. 运行 `schema_demo.py`

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\schema_demo.py
```

第一部分，完整写法与逐字段对照：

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

第二部分，两个反例：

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

运行截图：

![第3章 schema_demo.py 运行结果](screenshots/02-schema-demo.png)

## 3. 运行 `list_tools.py`

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\list_tools.py
```

工具清单：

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
```

第一个工具的原始 JSON：

```json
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
```

选择空间统计：

```text
模型的选择空间共 5 个工具。
工具越多，挑错的概率越高——不是越多越好，而是越清晰越好。
```

运行截图：

![第3章 list_tools.py 运行结果](screenshots/03-list-tools.png)

## 4. 确认 `.env` 仍在位

运行命令：

```powershell
Test-Path 'C:\Users\<your-username>\mini-workbuddy\code\.env'
```

输出：

```text
True
```

运行截图：

![第3章 确认 .env 存在](screenshots/04-env-check.png)

## 5. 运行 `main.py`

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

前面先打印工具清单（内容与第 3 节一致），随后三问三答：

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

运行截图：

![第3章 main.py 三问三答运行结果](screenshots/05-main-run.png)

## 6. 生成的 `fizz.py`

运行命令：

```powershell
Get-ChildItem -Name
```

输出：

```text
fizz.py
list_tools.py
main.py
schema_demo.py
```

运行截图：

![第3章 运行后确认 fizz.py 已生成](screenshots/06-fizz-exists.png)

补充核对文件属性：

```text
Name           Length LastWriteTime
----           ------ -------------
fizz.py           182 2026/12/18 14:13:36
list_tools.py    3153 2026/12/15 13:36:31
main.py          5120 2026/12/15 13:36:31
schema_demo.py   3463 2026/12/15 13:36:31
```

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

## 7. 结果分析

- 三个脚本均正常运行，均未出现 401、404、模型名错误或网络超时；
- `schema_demo.py`、`list_tools.py` 不依赖模型 API，可在没有 Key 的环境下单独运行；
- `main.py` 成功调用 DeepSeek 并完成三次工具调用，第三问走完 `Write` → `Bash` → 总结三轮循环；
- 第一问返回的时间与终端实际时间一致，说明模型确实调用了 `get_current_time`，而不是凭记忆作答；
- 第二问的数字来自 `count_text`，但模型改写了表述，丢掉了"共 1 行"，另补了标点统计；
- `fizz.py` 真实生成在 `code\ch03` 下，182 字节，输出与标准 FizzBuzz 一致；
- 本次运行使用了脚本内置的 `PermissionMode.BYPASS`，全程没有权限确认。
