# 第 4 章学习笔记：解剖 ReAct 循环

## 1. 本章目标

第 3 章末尾那句"模型若还要调工具，就回到第 2 步"，当时一句话带过。本章正面回答三个问题：

1. 一次任务到底要转几轮？

2. 什么时候停？

3. 停不下来怎么办？

做法是先用 `openai` SDK 手写一遍循环，看清本质；再换成 `Agent`，看框架把循环藏到哪里去了。

## 2. 核心概念

### 2.1 手写循环只有一件事

`bare_loop.py` 不 `import agentscope`，直接调接口，`bare_loop()` 函数本身 60 行。它的全部逻辑就是：



```
问模型 → 看它要不要工具 → 要就执行、把结果存回历史 → 再问一遍 → 直到它不要工具
```

跑出来的骶架是这样的：



```text
[第 1 轮] 模型返回 tool_calls=2
          → 调用 get_current_time({})
          → 调用 count_text({'text': '手写循环其实不复杂。'})
[第 2 轮] 模型返回 tool_calls=0
```

圈数不固定。正常结束时，圈数等于"出现工具调用的轮数加一"，最后一圈是来交答案的。这个任务要了两个工具，但两次调用在同一圈里，所以总共两圈。如果模型先查时间、看到结果再决定要不要数数，就会变成三圈。

**看输出要盯骶架，不要盯模型说了什么。** 措辞每次都会变，`tool_calls=2 → tool_calls=0` 这个形状不会变。

### 2.2 循环凭什么停

"任务做完自然就停"这话大体对，但"做没做完"只有模型自己知道。你能看见的信号只有一个：这次响应里有没有 `tool_calls`。

这条判断成立的前提是模型**愿意**主动要工具，而它愿不愿意，多半取决于工具描述写得清不清楚——描述含糊，它宁愿凭记忆硬答。这又绕回第 3 章。

除了正常收敛，还有三条终止路径：撞上 `max_iters`、用户中断、异常没接住。前两条是正常收场（前提是留了入口），第三条是进程直接崩掉。

### 2.3 `finish_reason` 也得看一眼

只盯 `tool_calls` 不够。模型输出有长度上限，撞上时 `finish_reason` 会变成 `length` 而不是 `stop`，掉在哪儿后果不同：



| 掉断位置       | 表现                                  | 后果                     |
| ---------- | ----------------------------------- | ---------------------- |
| 正文中间       | 没有 `tool_calls`，循环按正常结束处理            | 交出去的是一句半截话，而且不报错       |
| 工具参数中间     | 有 `tool_calls`，但参数 JSON 没闭合          | `json.loads` 抛 `JSONDecodeError` |

四个常见取值：`stop` 正常说完、`tool_calls` 要调工具、`length` 被截断、`content_filter` 被安全策略拦下。前两种可以往下走，后两种要按异常处理。

用框架时，`MODEL_CALL_END` 事件的 `finished_reason` 只有 `completed` 和 `interrupted` 两个值，**不告诉你有没有被长度截断**，这个检查要自己做。

### 2.4 工具调用必须原样存回历史

"历史"就是 `messages` 这个列表，每次调用模型都整个发过去。模型之所以"记得"前几轮，不是它自带记忆，而是你每次都把这份记录重新递了一遍。

模型这一轮的回复不只有话，还可能带 `tool_calls`，必须和文字一起，作为一条 `assistant` 消息存进去。存对了，历史是"一次调用紧跟一条结果"：



```json
[
  {"role": "user", "content": "现在几点？"},
  {
    "role": "assistant",
    "content": "",
    "tool_calls": [
      {"id": "call_abc", "type": "function",
       "function": {"name": "get_current_time", "arguments": "{}"}}
    ]
  },
  {"role": "tool", "tool_call_id": "call_abc", "content": "2026-12-18 15:02:09，星期五"}
]
```

**漏了那条 `assistant` 会怎样？** 历史里只剩一个 `tool` 在说"`call_abc` 办完了"，却找不到 `call_abc` 这次调用。接口校验直接 400，大意是 `messages with role 'tool' must be a response to a preceding message with 'tool_calls'`。

所以 `tool_calls` 不只是给模型看的上下文，它还是那条 `tool` 消息的出身证明。

### 2.5 结果靠编号配对

每条工具结果要带上"我回答的是哪一次调用"，编号就是 `tool_calls` 里的 `tc.id`，填进 `tool_call_id`。接口靠编号认领，不看它排第几个。

规则很简单：有一次调用就回一条结果，三个工具就三条 `tool` 消息，各带各的 `tool_call_id`；少一条就报错。顺序上建议照调用次序排，按编号匹配本来不吃亏，打乱了却可能在别的实现上出问题。

### 2.6 异常必须变成结果

`try` 要同时包住两件事：解析参数、执行工具。常见写法是只包后一件，看着合理，直到某天模型给出少个引号的 JSON：



```
{"text": "手写循环其实不复杂。}
```

`json.loads` 当场抛 `JSONDecodeError`，它在 `try` 外面，程序直接退出，前面十几轮一起没了。

第二个坑更隐蔽：模型说要调 `read_file`，可注册表里只有两个函数，`REGISTRY["read_file"]` 抛 `KeyError`，一样能崩。所以要先查表再调用，并且把可用工具名一起回给它——模型正是靠这句才知道该改成什么。

异常不是要处理掉的麻烦，而是下一轮的输入。

### 2.7 手写版漏了七件事

60 行能跑通，但它只是演示级：



| 缺口     | 手写版的问题                             | 谁来补        |
| ------ | ---------------------------------- | ---------- |
| 并发执行   | 三个文件用 `for` 串行读，多等两份时间              | 框架按 `is_concurrency_safe` 分批 |
| 错误回灌   | 只做了最粗一层，超时、超大返回值、超长错误都不管           | 第 6 章      |
| 迭代上限   | 撞上限只丢一句失败说明，已查到的内容全丢               | 框架会再催一次     |
| 上下文压缩  | `messages` 只增不减，几十轮后撑爆窗口            | 本书不展开       |
| 权限拦截   | 模型说要调什么就调什么，`rm -rf ./src` 也会照跑     | 第 5、7 章    |
| 中断     | 没有入口，`Ctrl+C` 后历史停在"有调用没结果"的非法状态   | 第 12 章      |
| 结构化输出  | 要 JSON 却回一段"好的，我这就为您整理"             | 第 8 章       |

### 2.8 权限其实是两件事

这一条最容易被一句话糊过去，得拆开看。

**第一件是边界，工具能不能做到。** `Read` 收到工作区外的绝对路径会照读，`Write` 会照写。它没有"我该待在哪"的概念，路径对它就是个字符串。提示词解决不了这件事：写十遍"不要访问工作区外的文件"，它依然可能某次顺手看一眼——不是想造反，是它不知道边界在哪，也没有"工作区"这个参照系可以自检。

工程上的正解叫路径归一化：



```python
ROOT = Path("./workspace").resolve()

def safe_path(p: str) -> Path:
    target = (ROOT / Path(p).expanduser()).resolve()   # ~、..、软链接全展开
    if not target.is_relative_to(ROOT):                # 绝对路径会顶掉 ROOT，靠这行拦
        raise PermissionError(f"{p} 不在工作区内")
    return target
```

`ROOT / "/etc/passwd"` 的结果就是 `/etc/passwd`，右边的绝对路径直接覆盖左边，所以那行校验不是冗余，是唯一的拦截点。这一层管得住走路径的读写工具，**管不住 `Bash`**——它收的是一个字符串，`cd /` 就出去了，只能换执行环境。

**第二件才是审批，要不要做。** 同一个写操作落在 `./tmp` 和 `./src`，风险不是一回事。这是 `PermissionMode` 管的事。

**边界拦能力，审批拦意图。** 缺边界，一次误判就是既成事实；缺审批，边界之内"合法但不该做"的操作照样发生。

### 2.9 `Agent` 把循环藏进了事件流

换成框架后，`for i in range(...)` 那行没了。数圈数、往 `messages` 追加、判断要不要再问，几十行全被 `Agent` 收走。想知道转了几轮，只能自己数事件。

循环并没有消失，只是换了个位置：手写版的 `for` 用来数圈数，这里的 `for` 改成收事件。

每一轮，`Agent` 在统一决策点检查状态，然后选一条路：



| 分支 | 触发条件                  | 产出                                    |
| -- | --------------------- | ------------------------------------- |
| 推理 | 需要问模型                 | `MODEL_CALL_START` 及后续内容块事件           |
| 行动 | 模型要求调用工具              | `TOOL_CALL_*` / `TOOL_RESULT_*`       |
| 宽限 | 撞上 `max_iters`         | 注入 `HINT_BLOCK`，关工具或换结构化输出工具，逼它交结果   |
| 退出 | 模型不再要工具，或收尾那轮也没交出结果 | `REPLY_END`                           |

跟循环直接相关的事件只有四组：`REPLY_START` / `REPLY_END`（一对括号）、`MODEL_CALL_*`（问一次模型）、`TOOL_CALL_*`（点名要工具，参数一点点拼出来）、`TOOL_RESULT_*`（执行结果一点点回传）。

`MODEL_CALL_START` 出现第二次、第三次，就是循环转了不止一圈；`TOOL_CALL_START` 连着出现两三次，是因为模型一次发起了两三个调用。

### 2.10 时间线打印器的三样东西

`main.py` 里那个打印器不是装饰，三样东西各管一件事：



| 组件              | 管什么  | 做法                                              |
| --------------- | ---- | ----------------------------------------------- |
| `DEPTH`         | 缩进   | 事件名映射层级，`"  " * depth`；没登记过的默认按 1 层，不至于挤到最左 |
| `IGNORE_EVENTS` | 过滤   | 去掉无载荷的过渡事件（`TOOL_CALL_END`、`*_START`）和 `HINT_BLOCK`，也跳过所有 `*_DELTA` |
| `payload()`     | 挑字段  | 工具调用只取工具名、模型调用只取 `in=/out=`、`REPLY_END` 只取结束原因 |

第 11 章的前端就是把这套东西换个皮：`print` 换成创建 DOM 节点，`"  " * DEPTH` 换成 CSS 的 `padding-left`，`payload()` 换成往节点里填文本。

### 2.11 三个容易看错的地方

**① `MODEL_CALL_END` 排在 `TOOL_RESULT_END` 前面。** 第一次看会觉得错。原因是模型一边生成一边就把"要调哪两个工具"说出来了，`TOOL_CALL_START` 陆续发出，直到这段生成写完才发 `MODEL_CALL_END`；工具要等参数齐了才开跑，结果自然落在后面。

**② 缩进是归类，不是括号。** `TOOL_RESULT_END` 缩两级，和 `TOOL_CALL_START` 平级，但它实际发生在 `MODEL_CALL_END` 之后。左边毫秒看时间，缩进看归属。

**③ 时间线证明不了并发。** 两个 `TOOL_CALL_START` 挨得再近也不算证据——`get_current_time` 和 `count_text` 都是瞬时返回，串行跑撑死差一两毫秒，早被网络抖动盖过去。真想弄明白，把两个工具改成 `async` 各加 `await asyncio.sleep(0.5)`，两条结果还落在同一毫秒才是真并发。

### 2.12 控制循环：`ReActConfig`

手写版圈数自己数，现在挪到配置对象上。



| 参数                                   | 默认值                                                | 作用                          |
| ------------------------------------ | -------------------------------------------------- | --------------------------- |
| `max_iters`                          | 50                                                 | 最多多少轮推理-行动迭代                |
| `structured_output_grace_iters`      | 5                                                  | 超过 `max_iters` 后额外允许的轮数     |
| `stop_on_reject`                     | `False`                                            | 工具调用被拒绝时是否立刻终止（第 7 章才有意义）   |
| `interruption_message`               | `'I notice the interruption. How can I help you?'` | 被中断时补的那句话                   |
| `interruption_raise_cancelled_error` | `False`                                            | 中断时是否抛 `CancelledError`      |

`max_iters` 默认 50，比大多数人以为的大得多：读十个文件、改五处代码、跑三次测试，五十轮并不夸张。但它同时是**成本开关**——每轮都是一次调用，撞上限后还有一次强制收尾，最坏 51 次请求。

撞上限不会立刻停：框架先塞一条提示，要模型把已查到的内容整理成文字交出来，同时把 `tool_choice` 设为 `"none"`、工具全关。只要这次强制收尾跑过，`finished_reason` 就记成 `exceed_max_iters`，哪怕模型已经写出完整答复。它只回答"轮数用超没有"，不回答"东西交出来没有"——后者看最终回复的 `get_text_content()` 是否为空。

### 2.13 三个常见错误

**错误 1：以为 `reply()` 只调用一次模型。** 这一行背后可能是 2 次，也可能是 20 次。按"一次 reply = 一次调用"估成本会低估得离谱。正确做法是读 `reply.usage` 里的 `input_tokens` / `output_tokens`（一次 reply 内所有调用的累计），或者数 `MODEL_CALL_END` 的个数。

**错误 2：把 `TOOL_CALL_START` 当成"工具已经执行完了"。** 它只表示模型发起了调用。工具可能还在跑（`TOOL_RESULT_START`）、可能卡在权限确认（`REQUIRE_USER_CONFIRM`）、也可能失败（`TOOL_RESULT_END` 且 `state="error"`）。界面上这三个时刻该显示不同状态。

**错误 3：在 `system_prompt` 里写"最多转三轮"。** 模型对数量约束执行力很弱，`max_iters` 才是硬约束。能用配置解决的，不要用提示词解决。

## 3. 实操环境



* 操作系统：Windows PowerShell 5.1

* Python：`C:\Users\<your-username>\.venv\Scripts\python.exe`（uv 创建，CPython 3.13.7）

* AgentScope：2.0.13

* openai SDK：3.69.1（AgentScope 的依赖已带入，无需额外安装）

* 模型服务：DeepSeek OpenAI 兼容接口

* 模型名称：deepseek-chat

* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch04`

第 4 章没有新增依赖，继续复用第 1 章的虚拟环境和 `.env`。

## 4. 实操步骤

### 4.1 进入第 4 章目录并查看文件



```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch04'
Get-ChildItem -Name
```

实际文件列表：



```text
bare_loop.py
main.py
```

### 4.2 运行 `bare_loop.py`（手写循环）



```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\bare_loop.py
```

该脚本不经过 AgentScope，直接用 `openai` SDK 调接口，每轮打印模型返回了几个 `tool_calls`。

### 4.3 运行 `main.py`（框架版 + 事件时间线）



```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

同一个任务交给 `Agent`，用事件流把循环的每一拍按"层级 + 耗时"摊开，最后打印统计汇总。

## 5. 运行结果总结



1. `bare_loop.py` 跑出两圈：第 1 轮 `tool_calls=2`（同时要 `get_current_time` 和 `count_text`），第 2 轮 `tool_calls=0`，循环按正常路径结束。

2. `main.py` 同样两圈：`MODEL_CALL_START` 出现两次，`TOOL_CALL_START` 出现两次，两条 `TOOL_RESULT_END` 都是 `success`。

3. 时间线证实了课程里那个反直觉的顺序：`MODEL_CALL_END` 在 1062ms，`TOOL_RESULT_END` 在 1106ms，前者确实排在后者前面。

4. 两条 `TOOL_RESULT_END` 都停在 1106ms，无法据此判断是否并发——课程也明确说这个时间线证明不了。

5. 统计汇总为"模型调用 2 次｜工具调用 2 次｜token in=891 out=99｜总耗时 1455ms"，与事件里 `in=395+496`、`out=55+44` 完全对得上。

6. `REPLY_END completed`，说明这次回复正常走完。

7. 两条路的骶架一致：都问两次模型、调两次工具，区别只是手写版只打两行 `[第 N 轮]`，框架版换成了整条事件流。

## 6. 实际操作中的发现与问题总结

### 6.1 手写版和框架版的圈数能对上

`bare_loop.py` 打印 `[第 1 轮] tool_calls=2` → `[第 2 轮] tool_calls=0`，`main.py` 打印两次 `MODEL_CALL_START`、两次 `TOOL_CALL_START`。两边的圈数和工具调用次数完全一致，说明框架没有偷偷多转圈，只是把过程暴露得更细。

### 6.2 第 4 章的 `count_text` 和第 3 章的不是同一个

本章 `bare_loop.py` 里的 `count_text` 只返回"总字符数 10，其中中文 9 个字。"，没有第 3 章那个"共 1 行"的字段，docstring 也更短——因为它要手写 `TOOLS` 里的 JSON 描述，而不是靠 `FunctionTool` 自动生成。这是本章刻意简化，不是版本差异。

模型据此答"共 10 个字符，其中中文 9 个"，还补了一句"句末的'。'也算一个字符"——这个补充是模型自己算出来的，工具没返回。

### 6.3 模型会自己补工具没给的信息

`main.py` 的回答里出现了"（UTC 07:03）"。而 `get_current_time` 只返回 `2026-12-18 15:03:15，星期五`，**不含任何 UTC 字段**。07:03 是模型自己做时区换算得来的。

这次换算是对的，但它说明一件事：模型在工具结果之上还会叠加自己的推理，回答里混着"查来的"和"算来的"，两者在文本上看不出区别。

### 6.4 模型输出的 markdown 在终端里是原样显示的

`bare_loop.py` 的回答里带着 `**2026年12月18日 15:02:09（星期五）**` 这样的星号。命令行没有渲染层，星号就原样显示。这不是模型出错，是它按 markdown 习惯组织文本；真正要渲染得等第 11 章的前端。

### 6.5 时间主要花在等模型

总耗时 1455ms，其中第一次模型调用占了 1055ms（0 → 1062ms），第二次约 342ms，两个工具的实际执行加在一起只有约 44ms（1062 → 1106ms）。**慢的是等模型写字，不是干活。** 上下文越长这一趟越慢，token 也越贵。

### 6.6 token 统计可以手算核对

`MODEL_CALL_END` 第一次 `in=395 out=55`，第二次 `in=496 out=44`，加起来正好是汇总行的 `in=891 out=99`。这说明 `reply.usage` 那类数字是"一次回复内所有模型调用的累加"，不是最后一次的值。

### 6.7 缩进容易读成括号

`TOOL_RESULT_END` 缩进两级，看起来像是嵌在 `TOOL_CALL_START` 里面。实际上 `DEPTH` 记的是"这条事件属于哪一层决策"，不是"它时间上嵌在谁里面"。读时间线要按左边的毫秒看先后，按缩进看归属。

### 6.8 这一章没有出现截断和撞上限

`max_iters=10`，实际只用了两轮，远没碰到上限；`finish_reason` 也都是正常结束。想看 `exceed_max_iters` 怎么表现，得故意把 `max_iters` 改成 1 再跑——那属于主动构造异常场景，本次没有做。

## 7. 验收自检



* [x] 能说明手写循环的四件事：何时停、调用为何要存回历史、结果如何配对、异常如何处理；

* [x] 能说出 `tool_calls` 为空是循环的正常终止信号；

* [x] 能说明 `finish_reason` 的 `stop` / `tool_calls` / `length` / `content_filter` 各是什么意思；

* [x] 能解释漏存 `assistant` 消息为什么会导致 400；

* [x] 能说出 `tool_call_id` 配对的作用，以及"一次调用回一条结果"的规则；

* [x] 能列出手写版漏掉的七件事，以及各自由哪一章补；

* [x] 能区分权限里的"边界"和"审批"，并说明 `safe_path` 那条校验为什么不可省；

* [x] 能读懂事件时间线：`MODEL_CALL_START` 数圈数、`MODEL_CALL_END` 与 `TOOL_RESULT_END` 的先后、缩进的含义；

* [x] 能说明 `max_iters` 默认 50 为什么既是安全阀也是成本开关；

* [x] 两个脚本均已运行并获得输出，圈数与课程示例一致。

## 8. 学习心得

本章可以先记两点：一是如果手写那 60 行看懂了，那么框架里那些事件名就不再是黑话——`MODEL_CALL_START` 如果出现两次，那么就是循环转了两圈；二是 `MODEL_CALL_END` 排在 `TOOL_RESULT_END` 前面这种"看起来反了"的顺序，背后其实是"模型一边生成一边就把工具点名了"，想清楚生成和执行是两条并行的时间线。

## 9. 参考资料



1. [mini-workbuddy 在线课程](https://datawhalechina.github.io/mini-workbuddy/)

2. [官方 GitHub 仓库](https://github.com/datawhalechina/mini-workbuddy)

3. [第 4 章：解剖 ReAct 循环](https://datawhalechina.github.io/mini-workbuddy/04-%E8%A7%A3%E5%89%96ReAct%E5%BE%AA%E7%8E%AF.html)

4. [AgentScope 2.0 文档](https://docs.agentscope.io/zh/versions/2.0.11)

5. [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)
