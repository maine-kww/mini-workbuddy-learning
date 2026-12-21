# 第 6 章实操回执与批改记录

本文件记录第 6 章 "操作任务单 → 实际执行回执 → 批改结论" 的完整过程。终端输出已脱敏，本地用户名统一替换为 `<your-username>`，API Key 不写入仓库。

## 一、操作任务单

### 任务 1：进入目录并查看文件

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch06'
Get-ChildItem -Name
```

**命令含义：**

| 命令片段 | 含义 |
| --- | --- |
| `cd '...'` | 切换终端到第 6 章代码目录 |
| `Get-ChildItem -Name` | 只列出文件名，不显示详细属性 |

应看到 `main.py`、`schema_demo.py`、`tool_demo.py` 三行。

### 任务 2：运行 `schema_demo.py`（不需要 Key）

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\schema_demo.py
```

**命令含义：**

| 命令片段 | 含义 |
| --- | --- |
| `C:\Users\<your-username>\.venv\Scripts\python.exe` | 使用第 1 章已装好 AgentScope 的虚拟环境 |
| `.\schema_demo.py` | 只用 Pydantic 生成并校验参数定义，不联网、不调模型 |

**观察清单：** `required` 里有几个字段、`sections` 有没有默认值、`style` 有没有、报错里带了什么信息。

### 任务 3：运行 `tool_demo.py`（不需要 Key）

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\tool_demo.py
```

**命令含义：**

| 命令片段 | 含义 |
| --- | --- |
| `.\tool_demo.py` | 不经过模型，直接把自定义工具跑一遍 |

**观察清单：** 三个属性打印成什么、权限询问返回什么、返回是分几块出来的。

### 任务 4：运行 `main.py`（需要 Key）

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

**命令含义：**

| 命令片段 | 含义 |
| --- | --- |
| `.\main.py` | 把两个工具挂到 `Agent` 上，让模型自己挑，最后回放这一轮的工具调用 |

**观察清单：** 装配了几个工具、模型实际调了哪个、参数是否完整、轨迹里的 `->` 和 `<-` 与回答正文能不能对上。

## 二、实际执行回执

### 回执 1：进入目录

```text
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch06'
PS C:\Users\<your-username>\mini-workbuddy\code\ch06> Get-ChildItem -Name
main.py
schema_demo.py
tool_demo.py
```

**批改：通过。** 三个脚本齐全，与课程页面标注一致。

### 回执 2：运行 `schema_demo.py`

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

**批改：通过。** 四处都对：

* 最外层 `"description": "生成报告的参数。"` 来自类的 docstring，不是任何一行代码写死的；
* `required` 只有 `["topic"]`，说明另外两个有默认值；
* `sections` 里**没有** `default`，`style` 里有 `"default": "markdown"` —— 这就是 `default_factory`（运行时生成）和固定默认值的区别；
* `title` 自动变成 `Topic`/`Sections`/`Style`，按字段名首字母大写生成，代码里没写。

第三段比课程示例多一行 `For further information visit https://errors.pydantic.dev/2.14/v/missing`，那是 Pydantic 的文档链接，本机版本 **2.14.4**，不影响结论。

### 回执 3：运行 `tool_demo.py`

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

**批改：通过。** 三段各自核对：

* 三个属性与 `__init__` 里的赋值一致，`params` 就是 `ReportInput` 的三个字段名；
* 权限返回 `ALLOW`，`message` 是 `check_permissions` 里写死的那句；
* 第三段证实了分块返回：`[running] is_last=False` 先出，内容是进度语；`[success] is_last=True` 后出，内容是骨架。**进度块和结果块是分开的两块**，这一点在第 4 个任务里会被抹平，见下方批改附注。

### 回执 4：运行 `main.py`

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

**批改：通过。** 逐项核对：

**① 装配正确。** 两个工具都在清单里，说明 `Toolkit(tools=[FunctionTool(...), ReportBuilder()])` 装配成功，函数工具和类工具一视同仁。

**② 模型只调了一个。** 轨迹里只有一条 `->`，`word_frequency` 没被调用——这个任务不需要统计词频，属于合理选择。挂上不等于会用。

**③ 参数完全正确。** `{"topic": "本周工作", "sections": ["进展", "问题", "下周计划"]}`，三个章节名从原话里提取，顺序保持，没有多传也没有漏传。这也印证了 `description` 里"报告主题，例如「本周工作」"这种写法的作用。

**④ 证据链完整。** 回答正文的骨架与 `<-` 后面的内容逐字对得上，可以确认是 `build_report` 生成的，不是模型自己编的。

### 批改附注：轨迹里那行 `<-` 是两块拼在一起的

`<- [success] 正在生成 3 个章节…# 本周工作 ## 1. 进展…` —— 开头"正在生成 3 个章节…"是**进度块**，后面才是**结果块**。

原因在 `print_trace` 的 `block_text`：它把 `output` 里的每一块文本取出来用空格拼接，而一次工具调用产生了 `running` 和 `success` 两块，于是进度语和骨架连成了一行。`state` 显示 `success`，记的是**块的最终状态**，中途的 `running` 不体现在这里。

对照回执 3 就清楚了：`tool_demo.py` 直接遍历 chunk，所以能看见 `[running]` 和 `[success]` 两块；`main.py` 走的是块级回放，只剩一行合并文本。

**这件事对第 11 章有直接影响**：前端要分块渲染进度和结果，不能把 `output` 简单 join 起来当一段文本用。

## 三、批改结论

* 三个脚本全部实际执行，输出与课程页标注一致；
* `schema_demo.py` 证明了 schema 完全由 Pydantic 生成：`required` 只有 `topic`，`sections` 的默认值不进 schema，`style` 的进；
* `ValidationError` 在业务逻辑之前拦下漏传，报错带字段名与传入值，模型据此可以自行重试；
* `tool_demo.py` 证明了工具可以脱离模型单独跑，且分块返回的 `running` / `success` 两块确实生效；
* `main.py` 装配两个工具，模型按需只调了 `build_report`，参数完整正确；
* 轨迹里的 `->` / `<-` 与回答正文逐字对得上，模型没有再创作，只是转述工具输出；
* 块级回放会把 `running` 和 `success` 拼成一行，`state` 只记最终态——这一点需要在第 11 章的前端分块渲染时注意；
* 本次没有出现 `TypeError`（`check_permissions` 参数）、`AttributeError`（漏 `super().__init__()`）、异步相关的报错，也没有出现 API Key、网络、401、404、模型名错误。
