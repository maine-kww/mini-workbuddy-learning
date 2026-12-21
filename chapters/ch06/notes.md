# 第 6 章学习笔记：工具不够用就自己造

## 1. 本章目标

前几章用的都是内置工具：读文件、写文件、改文件、搜索、跑命令。它们只做通用操作，不懂你的业务。本章回答三个问题：

1. 什么活该做成工具，什么活让模型现写脚本就行？
2. `FunctionTool` 和继承 `ToolBase` 怎么选？
3. 工具写完之后，怎么证明模型真的调了它？

## 2. 核心概念

### 2.1 判断标准不是"能不能做到"，而是"要不要重复做"

让模型自己写脚本当然能把事办成。但只适合一种情况：这个动作只做一次，跑完就不再复用。

要重复用就不一样了。同一个查订单的动作，今天 `requests`，明天 `httpx`，后天 `curl` 加管道，十次调用就有十份实现，他的字段名、超时、错误处理各不相同。出错的时候，手上就没有一份标准实现可以对照。

做成工具换来两件东西：

**一份标准实现。** 参数定义在 schema 里，模型漏传必填项时，错误会在函数真正干活之前作为工具结果回给模型，并说清错在哪。

**一套配套能力。** 进度流、结果截断、并发标记、调用日志、权限判定，这些都是框架围着"工具"这个抽象做的；写脚本都得自己重做一遍。

一句话：一次性、只读、几分钟跑完的，让模型现写；要反复用、要给别人用、要审计的，才做成工具。

### 2.2 两种写法

|  | `FunctionTool` | 继承 `ToolBase` |
| --- | --- | --- |
| 代码量 | 一个函数 | 一个类，实现 `check_permissions` 和 `call` |
| 参数定义 | 从类型注解和 docstring 自动推导 | 自己定义，通常写成 Pydantic 模型 |
| 返回值 | 字符串，也可返回 `ToolChunk` 或生成器 | `ToolChunk` 或生成器，可分多块返回 |
| 只读标记 | 构造时传 `is_read_only` | 在 `__init__` 里赋值 |
| 权限逻辑 | 默认要用户确认，可传 `permission` 覆盖 | 自己实现 `check_permissions` |
| 适合 | 纯计算、查表、调接口 | 耗时长、要报进度、要精细控制权限 |

怎么选，问三个问题：**会不会跑超过两秒？会不会产生副作用？要不要向用户报进度？** 有一个"是"就用 `ToolBase`，三个都是"否"用 `FunctionTool`。

### 2.3 参数为什么用 Pydantic 定义

工具的参数最终就是一份 JSON Schema。手写也行，但从 Pydantic 模型生成更省事，也不容易漏。

```python
class ReportInput(BaseModel):
    """生成报告的参数。"""
    topic: str = Field(description="报告主题，例如「本周工作」")
    sections: list[str] = Field(default_factory=list, description="报告的章节名列表，按顺序输出")
    style: str = Field(default="markdown", description="输出格式，可选 markdown 或 plain")
```

这份定义会变成：

```json
{
  "description": "生成报告的参数。",
  "properties": {
    "topic": {"description": "报告主题，例如「本周工作」", "title": "Topic", "type": "string"},
    "sections": {"description": "报告的章节名列表，按顺序输出", "items": {"type": "string"}, "title": "Sections", "type": "array"},
    "style": {"default": "markdown", "description": "输出格式，可选 markdown 或 plain", "title": "Style", "type": "string"}
  },
  "required": ["topic"],
  "title": "ReportInput",
  "type": "object"
}
```

三处值得停一下：

- **没有一行是手写的。** `type` 来自注解，`description` 来自 `Field`，最外层那句"生成报告的参数。"来自类的 docstring。
- **`sections` 的默认值没进 schema**，`style` 的进了。因为 `default_factory` 是运行时才生成的值，Pydantic 不把它写进 schema；`default="markdown"` 是固定值，照原样进。
- **`title` 是自动生成的**，按字段名首字母大写。

所以参数的描述要写到点上。"报告主题"模型只能猜，"报告主题，例如「本周工作」"它就知道往哪个方向填。格式和取值范围也写进去：日期写"格式 YYYY-MM-DD"，枚举写"可选 markdown 或 plain"。**模型看不到你的 Python 代码，它收到的只有这段 JSON。**

### 2.4 参数校验拦什么，不拦什么

`ValidationError` 会在业务逻辑开始之前抛出，报错里带着字段名和传进来的值：

```text
1 validation error for ReportInput
topic
  Field required [type=missing, input_value={'sections': ['进展']}, input_type=dict]
```

模型拿到这条错误，能自己改参数重试。这层校验靠脚本就得自己写一遍。

但它**只拦"漏传"和"类型不对"**，不拦"多传"。实测多给一个 schema 里没有的字段，不报错、直接被丢掉：

```text
>>> ReportInput(topic='x', 多余字段=1)
topic='x' sections=[] style='markdown'
```

因为 Pydantic 默认 `extra='ignore'`。要严格拦住，得配 `model_config = ConfigDict(extra='forbid')`，schema 里才会出现 `additionalProperties: false`。

### 2.5 一个完整的工具类

```python
class ReportBuilder(ToolBase):
    def __init__(self) -> None:
        super().__init__()
        self.name = "build_report"
        self.description = (
            "把给定的章节名列表拼成一份报告骨架。"
            "当用户要求「生成报告」「搭个提纲」时使用。"
            "注意：本工具只生成骨架，不会写文件。"
        )
        self.input_schema = ReportInput.model_json_schema()
        self.is_read_only = True
        self.is_concurrency_safe = True

    async def check_permissions(self, *_args, **_kwargs) -> PermissionDecision:
        return PermissionDecision(
            behavior=PermissionBehavior.ALLOW,
            message="build_report 是只读工具，自动放行。",
        )

    async def call(self, **kwargs) -> AsyncGenerator[ToolChunk, None]:
        ...
```

**`__init__` 里五个属性，每个定一件事：**

| 属性 | 作用 | 漏了会怎样 |
| --- | --- | --- |
| `name` | 模型调用时用的名字 | 生成 schema 时报错 |
| `description` | 模型判断"什么时候该用它"的全部依据 | 生成 schema 时报错 |
| `input_schema` | 参数定义 | 生成 schema 时报错 |
| `is_read_only` | 决定要不要走权限判定 | 装配得过，权限判定时才报错 |
| `is_concurrency_safe` | 允许被同时调用多次 | 装配得过，第一次调用才报错 |

五个一个都不能省。`ToolBase` 里它们是类型注解，不是赋值，没有默认值可依赖，漏了都会报错，只是报错时机不一样。

**`description` 那三句是三条不同的信息：** 第一句说做什么（拼成骨架），第二句说什么时候用（用户要报告、提纲时），第三句说边界（只生成骨架，不写文件）。最后一句最容易漏，也最容易出事——模型会以为工具已经把文件写好了，回头跟你说"已保存"。

工具内部抛错也一样。`raise ValueError("文件不存在")` 模型无从下手；`raise ValueError("文件不存在。路径 docs/README.md，可用 Glob 查找目录")` 它就知道下一步。**错误信息是写给模型看的，不是给日志看的。**

### 2.6 `check_permissions` 的参数按位置传进来

框架调它的时候是 `tool.check_permissions(tool_input, self.context)`——两个**位置参数**。

只写 `**kwargs`，一个位置参数都接不住，一被问权限就报 `TypeError: ... takes 1 positional argument but 3 were given`。`*_args, **_kwargs` 是能跑通的最省事写法；哪天要按参数做判断，换成 `tool_input, context` 就行。

三种返回值：只读返回 `ALLOW`，有副作用返回 `ASK` 等用户点确认，敏感操作返回 `DENY`。`ToolBase` 把它设成了抽象方法，不实现它，子类连实例化都过不去。

### 2.7 `call` 是 async 生成器，可以边跑边报进度

```python
yield ToolChunk(content=[TextBlock(text=f"正在生成 {len(args.sections)} 个章节…")],
                state="running", is_last=False)
await asyncio.sleep(0.05)
yield ToolChunk(content=[TextBlock(text="\n".join(lines))],
                state="success", is_last=True)
```

三个常用字段：

| 字段 | 作用 |
| --- | --- |
| `content` | 内容块列表，可以放文本，也可以放图片 |
| `state` | `running` / `success` / `error`，另有 `interrupted` / `denied` |
| `is_last` | 是不是最后一块 |

开头那块 `state="running"`、`is_last=False`，意思是"活儿已经开始了，结果还没到"。界面看到这两个字段，就能先把那句话显示出来，而不是干等。耗时的工具值得拆成两块：用户看到的是"正在生成 2 个章节…"，而不是一个转圈图标空转十秒。

### 2.8 `is_read_only` 决定"要不要判定"，不是"判定结果"

这条最容易理解反。标了 `True` 但实际会写文件，用户不会收到任何提示。原因在权限引擎的执行顺序：

- 只读调用有一条**快速通道**，`is_read_only` 为 `True` 时直接返回 `ALLOW`，你写的 `check_permissions` 根本不会被调用；
- 反过来说，一个工具需要停下来问用户，`is_read_only` 就必须是 `False`，否则那个 `ASK` 永远发不出去；
- 但 **deny 规则排在快速通道前面**，所以自己写死的 deny 仍然拦得住只读工具，快速通道不吞黑名单。

所以这个字段是运行时行为，不是注释。

### 2.9 挂到 `Toolkit` 只有一步

```python
Toolkit(tools=[FunctionTool(word_frequency, is_read_only=True), ReportBuilder()])
```

列表里每一项都会被转成 schema 发给模型，函数工具和类工具一样对待。装配就这一步，没有别的注册动作。

### 2.10 证据在 `agent.state.context` 里

模型说"我用了工具"不算数。`print_trace` 遍历 `agent.state.context` 里的每个块，按时间顺序打印：

```text
  -> build_report {"topic": "本周工作", "sections": ["进展", "问题", "下周计划"]}
  <- [success] 正在生成 3 个章节…# 本周工作 ## 1. 进展 ## 2. 问题 ## 3. 下周计划
```

`->` 是 `tool_call`，带工具名和参数；`<-` 是 `tool_result`，带状态和内容。

没有这段，你只能看到模型吐出一段提纲，分不清那是它自己编的还是你的代码生成的。有了 `->` 和后面那串参数，证据才齐。

### 2.11 四个容易踩的地方

**1. `check_permissions` 的参数不能只写 `**kwargs`** ——见 2.6。

**2. `is_read_only` 标错** ——标 `True` 会跳过 `check_permissions`，需要询问的工具永远问不出口。

**3. `call` 忘了写 `async`** ——它不是普通函数，是异步生成器。

**4. 忘了 `super().__init__()`** ——这个不会当场报错。框架在 `__call__` 里用 `getattr(self, "_middlewares", [])` 兜了底，工具照样跑。代价在以后：`ToolBase.__init__` 唯一的职责就是初始化中间件链，跳过它，以后给这个工具挂日志、挂超时、挂审计，全都会静默失效，而且不报错。查起来比报错难十倍。

## 3. 实操环境

* 操作系统：Windows（PowerShell）
* Python：`C:\Users\<your-username>\.venv\Scripts\python.exe`（uv 创建，CPython 3.13.7）
* AgentScope：2.0.13
* Pydantic：2.14.4（AgentScope 的依赖带入，无需额外安装）
* 模型服务：DeepSeek OpenAI 兼容接口
* 模型名称：deepseek-chat
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch06`

第 6 章没有新增依赖。`schema_demo.py`、`tool_demo.py` 不联网、不需要 API Key；`main.py` 需要 `.env` 已配好。

## 4. 实操步骤

### 4.1 进入目录

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch06'
Get-ChildItem -Name
```

实际文件：`main.py`、`schema_demo.py`、`tool_demo.py`。

### 4.2 先跑参数定义

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\schema_demo.py
```

### 4.3 再单独跑工具

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\tool_demo.py
```

**这个顺序不能颠倒。** 工具自己还有 bug，你却去调模型，结果就是在"模型为什么调不明白"和"工具为什么返回错"之间来回兜圈子，两头看着都像有问题。工具能脱离模型单独跑，是它最大的好处之一。

### 4.4 最后交给模型

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

## 5. 运行结果总结

1. `schema_demo.py` 生成了一份完整的 JSON Schema：`required` 只有 `["topic"]`，`sections` 无默认值，`style` 有 `"default": "markdown"`，`title` 自动变成 `Topic`/`Sections`/`Style`。
2. 同脚本第 3 段抛出 `ValidationError`，字段名、传入值、`type=missing` 齐全，业务逻辑一行都没跑。
3. `tool_demo.py` 打印出工具的三个属性（`build_report`、`is_read_only=True`、`['topic','sections','style']`），权限询问返回 `PermissionBehavior.ALLOW`。
4. 同脚本第 3 段逐块调用：先 `[running] is_last=False 正在生成 2 个章节…`，再 `[success] is_last=True` 加骨架，分块报进度确实生效。
5. `main.py` 装配了两个工具（`word_frequency`、`build_report`），模型只调了 `build_report` 一个。
6. 轨迹里参数完全正确：`{"topic": "本周工作", "sections": ["进展", "问题", "下周计划"]}`，三个章节名都从用户的话里提取，顺序保持。
7. 模型最后的回答就是工具输出的骨架，加了一句"骨架已生成，可以往各章节里填内容"。

## 6. 实际操作中的发现与问题总结

### 6.1 三个脚本的执行顺序本身是一份方法论

`schema_demo`（验参数）→ `tool_demo`（验工具）→ `main`（验装配），前两步都不碰模型、不联网。这样一旦出问题，范围是确定的：前面过了，问题就在装配或提示词上。

反过来先跑 `main.py`，报错信息是"模型没按预期调工具"，根本分不清是 schema 写错、`call` 抛异常、还是提示词没引导住。

### 6.2 `sections` 的默认值确实没进 schema

`schema_demo.py` 的输出里，`sections` 只有 `description`、`items`、`title`、`type` 四项，没有 `default`；而 `style` 有 `"default": "markdown"`。

原因是 `default_factory` 是**运行时**才调用一次生成的值，Pydantic 无法在生成 schema 时把它写死；固定的 `default="markdown"` 就能照原样写进去。

### 6.3 参数校验只管漏传和类型，不管多传

实测多传一个 schema 里没有的字段，不报错、静默丢弃（`extra='ignore'`）。带 `additionalProperties: false` 的严格 schema 才会拦住——这和第 3 章 `schema_demo.py` 里那两个"反例"讲的是同一件事，只是这里得自己配。

### 6.4 轨迹里那行 `<- [success]` 其实是两块拼在一起的

`<- [success] 正在生成 3 个章节…# 本周工作 ## 1. 进展…` —— 开头"正在生成 3 个章节…"是**进度块**，后面才是**结果块**。

原因是 `print_trace` 的 `block_text` 把 `output` 里的每一块文本取出来用空格拼接，而一次工具调用产生了 `running` 和 `success` 两块，于是进度语和骨架连成了一行。`state` 显示的是 `success`，也就是**块的最终状态**，中途的 `running` 不体现在这里。

所以"报进度"这件事在纯命令行回放里会被抹平：`tool_demo.py` 能看见两块（它直接遍历 chunk），`main.py` 的轨迹只剩一行合并文本。要在界面上真正分块显示，得走事件流那条路。

### 6.5 挂上两个工具，模型只调了一个

`word_frequency` 在清单里，但这次没被调用——轨迹里只有一条 `->`。说明工具挂上不等于会用，模型按需挑。

这也解释了"选择空间"这件事：第 3 章 `list_tools.py` 算过工具数量与选择空间的关系，这里是一个反向的例子——**工具多了不一定是好事，无关的工具只会增加误选概率**。

### 6.6 模型把工具输出原样贴回来了

Buddy 的回答就是 `build_report` 生成的骨架，末尾加一句"骨架已生成，可以往各章节里填内容。需要我调整章节顺序或格式，请告诉我。"

课程示例里那句是"骨架已经搭好，内容需要你自行补充"。措辞不同，性质一样：模型没有再创作，只是转述工具结果。

要验证这一点，靠的就是轨迹里那两行——`->` 的参数和 `<-` 的内容，与回答正文逐字对得上。

## 7. 验收自检

* [x] 能说明什么活该做成工具、什么活让模型现写脚本；
* [x] 能用三个问题判断该用 `FunctionTool` 还是 `ToolBase`；
* [x] 能说出 `__init__` 里五个属性各自的作用，以及漏了分别在什么时候报错；
* [x] 能解释 `description` 三句话各管什么，尤其是最后那句边界；
* [x] 能说明 `check_permissions` 为什么必须用 `*_args` 接位置参数；
* [x] 能解释 `is_read_only=True` 时 `check_permissions` 为什么不会被调用，以及 deny 规则为什么仍生效；
* [x] 能说出 `ToolChunk` 的 `state` / `is_last` 在分块返回里怎么用；
* [x] 能解释"先测工具、再交给模型"这个顺序的道理；
* [x] 能读懂 `agent.state.context` 回放里的 `->` 和 `<-`；
* [x] 三个脚本均已运行并获得输出，参数与轨迹可逐项核对。

## 8. 学习心得

本章最有用的不是"怎么写工具"，而是"怎么证明工具真的被用了"。`main.py` 最后那段轨迹把 `->` 和 `<-` 摆出来，一眼就能看出模型是自己编的还是拿了你代码的输出——这一条比前面几章的"看终端里模型说了什么"更踏实。

第二个收获是问题的定位顺序：三个脚本从"不联网验参数"到"不联网验工具"再到"交给模型跑"，你会发现每往后一步，出问题的范围就缩小一圈。

## 9. 参考资料

1. [mini-workbuddy 在线课程](https://datawhalechina.github.io/mini-workbuddy/)

2. [官方 GitHub 仓库](https://github.com/datawhalechina/mini-workbuddy)

3. [第 6 章：工具不够用就自己造](https://datawhalechina.github.io/mini-workbuddy/06-%E5%B7%A5%E5%85%B7%E4%B8%8D%E5%A4%9F%E7%94%A8%E5%B0%B1%E8%87%AA%E5%B7%B1%E9%80%A0.html)

4. [AgentScope 2.0 文档](https://docs.agentscope.io/zh/versions/2.0.11)

5. [Pydantic 文档](https://docs.pydantic.dev/)

6. [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)
