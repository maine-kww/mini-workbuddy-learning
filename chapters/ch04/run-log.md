# 第 4 章运行记录

本文件记录第 4 章脱敏后的终端运行过程。API Key 已隐藏，本地用户名统一替换为 `<your-username>`。

## 1. 进入目录并查看文件

```powershell
PS C:\Users\<your-username>> cd 'C:\Users\<your-username>\mini-workbuddy\code\ch04'
PS C:\Users\<your-username>\mini-workbuddy\code\ch04> Get-ChildItem -Name
bare_loop.py
main.py
```

运行截图：

![第4章进入目录并查看文件](screenshots/01-ch04-file-list.png)

## 2. 运行 `bare_loop.py`（手写循环）

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\bare_loop.py
```

输出：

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

运行截图：

![第4章 bare_loop.py 手写循环运行结果](screenshots/02-bare-loop.png)

## 3. 运行 `main.py`（框架版 + 事件时间线）

运行命令：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

输出：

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

运行截图：

![第4章 main.py 事件时间线运行结果](screenshots/03-main-timeline.png)

## 4. 结果分析

两个脚本跑的是同一个任务、同一份工具实现，可以逐项对照：

| 观察项 | 手写版 | 框架版 | 结论 |
| --- | --- | --- | --- |
| 循环圈数 | `第 1 轮 tool_calls=2` → `第 2 轮 tool_calls=0` | `MODEL_CALL_START` 出现 2 次 | 两边都是两圈，骶架一致 |
| 工具调用次数 | 第 1 轮两个调用 | `TOOL_CALL_START` 2 次、`TOOL_RESULT_END` 2 次 | 一致 |
| 过程可见度 | 只打两行轮次 | 整条事件时间线（含耗时、token、状态） | 框架把过程摊开了 |
| 结束状态 | `return choice.content` | `REPLY_END completed` | 都是正常收敛 |
| 上限控制 | `max_iters=5` 写在函数签名 | `ReActConfig(max_iters=10)` 写在配置对象 | 位置变了，作用一样 |

其他几条观察：

- `MODEL_CALL_END`（1062ms）早于 `TOOL_RESULT_END`（1106ms），因为模型一边生成一边就把工具点名了，生成写完才结束这次模型调用，工具要等参数齐了才开跑；
- 两条 `TOOL_RESULT_END` 都停在 1106ms，无法据此判断工具是否并发执行；
- 总耗时 1455ms 里，两次模型调用约占 1404ms，工具执行合计约 44ms；
- token 累加可核对：`in=395+496=891`、`out=55+44=99`，与汇总行一致；
- 模型回答中的 `**…**`、`（句末的"。"也算一个字符）`、`（UTC 07:03）` 都是模型自行组织或推算的内容，工具没有返回这些信息；
- 本次 `max_iters=10` 远超实际所需的两轮，没有触发 `exceed_max_iters`，也没有出现 `error` 或 `interrupted`。
