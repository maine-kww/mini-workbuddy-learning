# 第 4 章实操回执与批改记录

本文件记录第 4 章 "操作任务单 → 实际执行回执 → 批改结论" 的完整过程。终端输出已脱敏，本地用户名统一替换为 `<your-username>`，API Key 不写入仓库。

## 一、操作任务单

### 任务 1：进入第 4 章目录并查看文件



```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch04'
Get-ChildItem -Name
```

**命令含义：**



| 命令片段                | 含义               |
| --------------------- | ---------------- |
| `cd '...'`            | 切换终端到第 4 章代码目录   |
| `Get-ChildItem -Name` | 只列出文件名，不显示详细属性   |

### 任务 2：运行 `bare_loop.py`



```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\bare_loop.py
```

**命令含义：**



| 命令片段                                                | 含义                              |
| --------------------------------------------------- | ------------------------------- |
| `C:\Users\<your-username>\.venv\Scripts\python.exe` | 使用第 1 章已安装 AgentScope 的虚拟环境 Python |
| `.\bare_loop.py`                                    | 运行手写版 ReAct 循环，不经过 AgentScope  |

该脚本直接用 `openai` SDK 调接口，每轮打印模型返回了几个 `tool_calls`。观察重点是轮次骶架，不是模型措辞。

### 任务 3：运行 `main.py`



```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

**命令含义：**



| 命令片段        | 含义                                |
| ----------- | --------------------------------- |
| `.\main.py` | 同一任务交给 `Agent`，用事件流打印时间线并统计调用次数与耗时 |

**观察清单：** 循环转了几圈（数 `MODEL_CALL_START`）、`MODEL_CALL_END` 与 `TOOL_RESULT_END` 的先后、缩进的含义、时间花在哪、`REPLY_END` 的结束原因。

## 二、实际执行回执

### 回执 1：进入目录并列出文件



```text
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch04'
PS C:\Users\<your-username>\mini-workbuddy\code\ch04> Get-ChildItem -Name
bare_loop.py
main.py
```

**批改：通过。** 第 4 章两个脚本完整存在，与课程页面标注一致。

### 回执 2：运行 `bare_loop.py`



```text
>>> 现在几点？顺便数一下这句话有多少字：手写循环其实不复杂。

  [第 1 轮] 模型返回 tool_calls=2
          → 调用 get_current_time({})
          → 调用 count_text({'text': '手写循环其实不复杂。'})
  [第 2 轮] 模型返回 tool_calls=0

<<< 现在时间是 **2026年12月18日  15:02:09（星期五）**。

“手写循环其实不复杂。”这句话共有 **10 个字符**，其中中文 **9 个** 字**（句末的“。”也算一
个字符）**。
```

**批改：通过。** 骶架与课程示例一致：

* 第 1 轮同时要了两个工具（`tool_calls=2`），两个调用落在同一圈里；

* 第 2 轮 `tool_calls=0`，命中 `if not choice.tool_calls`，循环返回最终回答；

* 总共两圈，符合"出现工具调用的轮数加一"这条规律。

两点观察：回答里的 `**…**` 是模型按 markdown 习惯输出的强调符，命令行没有渲染层所以原样显示；"句末的'。'也算一个字符"是模型自己在工具结果之上补的解释，工具只返回了"总字符数 10，其中中文 9 个字"。

### 回执 3：运行 `main.py`



```text
>>> 你：现在几点？顺便数一下这句话有多少字：手写循环其实不复杂。
------------------------------------------------------------------------
       0ms  REPLY_START
       7ms    MODEL_CALL_START
     996ms      TOOL_CALL_START       get_current_time
    1011ms      TOOL_CALL_START       count_text
    1062ms    MODEL_CALL_END  in=395 out=55
    1106ms      TOOL_RESULT_END       success
    1106ms      TOOL_RESULT_END       success
    1112ms    MODEL_CALL_START
    1454ms    MODEL_CALL_END  in=496 out=44

现在是 2026年12月18日 15:03:15（UTC 07:03）。“手写循环其实不复杂。”共 10 个字符，9 个中文字。

    1454ms  REPLY_END  completed
------------------------------------------------------------------------
模型调用 2 次｜工具调用 2 次｜token in=891 out=99｜总耗时 1455ms
```

**批改：通过。** 逐项核对：

**① 圈数对得上。** `MODEL_CALL_START` 两次、`TOOL_CALL_START` 两次，与手写版的 `tool_calls=2 → 0` 完全一致。

**② 反直觉的顺序得到实证。** `MODEL_CALL_END` 在 1062ms，`TOOL_RESULT_END` 在 1106ms，前者确实排在后者前面：模型一边生成一边就把工具点名了，生成写完才发 `MODEL_CALL_END`，工具等参数齐了才开跑。

**③ 时间分布清楺。** 总耗时 1455ms，第一次模型调用占 1055ms，第二次约 342ms，两个工具执行合计约 44ms。慢在等模型，不在干活。

**④ token 可手算核对。** `in=395+496=891`、`out=55+44=99`，与汇总行完全一致。

**⑤ 正常收场。** `REPLY_END completed`，没有 `exceed_max_iters`、`error` 或 `interrupted`。

**⑥ 无法据此判断并发。** 两条 `TOOL_RESULT_END` 都停在 1106ms，既可能并发也可能只是都太快，课程也明确说这张时间线证明不了，要验证得自己改 `async` + `sleep` 再跑。

另注：回答里的"UTC 07:03"不是工具返回的，`get_current_time` 只给本地时间和星期，这个换算是模型自己算的。

## 三、批改结论



* 第 4 章两个脚本均已成功运行，且跑的是同一个任务，结果可横向对比；

* 已通过 `bare_loop.py` 看清循环骶架：`tool_calls=2 → tool_calls=0`，两圈收敛；

* 已通过 `main.py` 看到框架版把同样的循环摊成事件流：两次模型调用、两次工具调用、两条成功结果；

* 已实证 `MODEL_CALL_END` 早于 `TOOL_RESULT_END` 这个反直觉顺序，并理解其成因；

* 已核对 token 累加关系，理解 `usage` 是一次回复内所有模型调用的累计；

* 已观察到模型会在工具结果之上补充自行推理的信息（markdown 强调符、"句末标点也算字符"、UTC 换算），这部分不属于工具输出；

* 本次没有出现 API Key、网络、401、404、模型名错误，也没有触发 `max_iters` 上限。
