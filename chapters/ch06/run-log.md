# 第 6 章运行记录

本文件记录第 6 章脱敏后的终端运行过程。API Key 已隐藏，本地用户名统一替换为 `<your-username>`。

## 1. 进入目录并查看文件

```powershell
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch06'
PS C:\Users\<your-username>\mini-workbuddy\code\ch06> Get-ChildItem -Name
main.py
schema_demo.py
tool_demo.py
```

运行截图：

![第6章进入目录并查看文件](screenshots/01-ch06-file-list.png)

## 2. 运行 `schema_demo.py`（参数定义，不联网）

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\schema_demo.py
```

输出：

```text
--- 1. 生成 JSON Schema
{
  "description": "生成报告的参数。",
  "properties": {
    "topic": {
      "description": "报告主题，例如「本周工作」",
      "title": "Topic",
      "type": "string"
    },
    "sections": {
      "description": "报告的章节名列表，按顺序输出",
      "items": {
        "type": "string"
      },
      "title": "Sections",
      "type": "array"
    },
    "style": {
      "default": "markdown",
      "description": "输出格式，可选 markdown 或 plain",
      "title": "Style",
      "type": "string"
    }
  },
  "required": [
    "topic"
  ],
  "title": "ReportInput",
  "type": "object"
}

--- 2. 只传必填项，其余走默认值
topic='本周工作' sections=[] style='markdown'

--- 3. 漏传必填项，校验在干活之前拦下来
1 validation error for ReportInput
topic
  Field required [type=missing, input_value={'sections': ['进展']}, input_type=dict]
    For further information visit https://errors.pydantic.dev/2.14/v/missing
```

运行截图：

![第6章 schema_demo.py 生成与校验参数](screenshots/02-schema-demo.png)

## 3. 运行 `tool_demo.py`（工具本体，不联网）

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\tool_demo.py
```

输出：

```text
--- 1. 工具的基本信息
name        = build_report
is_read_only= True
params      = ['topic', 'sections', 'style']

--- 2. 问一句权限
behavior = PermissionBehavior.ALLOW
message  = build_report 是只读工具，自动放行。

--- 3. 真正调用，逐块看返回
[running] is_last=False
正在生成 2 个章节…
[success] is_last=True
# 本周工作

## 1. 进展

## 2. 问题
```

运行截图：

![第6章 tool_demo.py 逐块查看工具返回](screenshots/03-tool-demo.png)

## 4. 运行 `main.py`（挂到 Agent 上）

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

输出：

```text
======================================================================
当前挂上的工具
  · word_frequency
  · build_report
======================================================================

>>> 你：帮我搭一份「本周工作」的报告提纲，包含进展、问题、下周计划三部分。

<<< Buddy：# 本周工作

## 1. 进展

## 2. 问题

## 3. 下周计划

骨架已生成，可以往各章节里填内容。需要我调整章节顺序或格式，请告诉我。

======================================================================
这一轮模型实际做了什么（按时间顺序）
  -> build_report {"topic": "本周工作", "sections": ["进展", "问题", "下周计划"]}
  <- [success] 正在生成 3 个章节…# 本周工作 ## 1. 进展 ## 2. 问题 ## 3. 下周计划
======================================================================
```

运行截图：

![第6章 main.py 装配工具并回放调用轨迹](screenshots/04-main-run.png)

## 5. 结果分析

三个脚本从"不碰模型"到"交给模型"，可以逐层对照：

| 层次 | 脚本 | 验的是什么 | 是否需要 Key |
| --- | --- | --- | --- |
| 参数 | `schema_demo.py` | Pydantic 生成的 schema 对不对、校验拦不拦得住 | 否 |
| 工具 | `tool_demo.py` | 属性齐不齐、权限返回什么、分块是否生效 | 否 |
| 装配 | `main.py` | 工具挂没挂上、模型挑哪一个、参数传对没有 | 是 |

其他几条观察：

- `sections` 用的是 `default_factory`，默认值不进 schema；`style` 是固定默认值，`"default": "markdown"` 照原样进；
- `required` 只有 `topic`，另外两个有默认值，漏传这两个不会报错；
- 多传一个 schema 里没有的字段不报错、被静默丢弃（Pydantic 默认 `extra='ignore'`），要严格拦需配 `additionalProperties: false`；
- `tool_demo.py` 能看到 `[running]` 和 `[success]` 两块，`main.py` 的轨迹只剩一行，因为 `block_text` 把 `output` 里各块用空格拼了起来，`state` 记的是最终态；
- 轨迹里只有一条 `->`，说明 `word_frequency` 没被调用，模型按需挑工具；
- 回答正文与 `<-` 后面的内容逐字一致，模型只是转述工具输出，没有再创作。
