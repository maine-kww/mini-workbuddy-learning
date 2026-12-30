# 第 13 章运行记录

> 时间：2026-12-30 09:10 起
> 机器：Windows / PowerShell 7；`MOCK=1`；端口 8023
> 目录：`C:\Users\<your-username>\mini-workbuddy\code\ch13`
> 会话：`be36b7805c63`

## 1. 起服务（一次失败，一次成功）

失败的方式：

```
PS C:\...\ch13> Start-Process -FilePath 'C:\...\python.exe' -ArgumentList '.\main.py' -RedirectStandardOutput '.\ch13.log'
PS C:\...\ch13> Get-Item .\ch13.log | Select-Object Length
Length
------
     0
```

端口未监听，`Stop-Process` 清掉 PID 29312 / 33520。

成功的方式（后台任务 + 绝对路径）：

```
PS C:\...\ch13> $env:MOCK = '1'; $env:PORT = '8023'
PS C:\...\ch13> & 'C:\Users\<your-username>\.venv\Scripts\python.exe' 'C:\Users\<your-username>\mini-workbuddy\code\ch13\main.py' 2>&1
[telemetry] 记录写到 C:\Users\<your-username>\mini-workbuddy\code\ch13\logs\usage.jsonl
[telemetry] 价格 输入 2.0 元/百万，输出 8.0 元/百万
INFO:     Uvicorn running on http://127.0.0.1:8023 (Press CTRL+C to quit)
```

## 2. 跑一轮带工具的会话

`http://127.0.0.1:8023/` → "帮我写文件，建个 notes.md" → 允许一次 → 等 `done`。

帧序与第 12 章一致（`REQUIRE_USER_CONFIRM` → `confirm_required` → `TOOL_RESULT_*` → 第二次 `MODEL_CALL_START` → `REPLY_END` → `done`），唯一区别是每一帧都多记了一笔账。

## 3. `/api/usage`

```json
{
  "summary": {
    "model_calls": 3,
    "tool_calls": 1,
    "input_tokens": 540,
    "output_tokens": 31,
    "cached_tokens": 0,
    "cost": 0.001328,
    "elapsed_ms": 761,
    "slowest": { "kind": "model_call", "input_tokens": 180, "output_tokens": 4, "elapsed_ms": 426, "cost": 0.000392 },
    "failed_tools": []
  },
  "price": { "in": 2.0, "out": 8.0 }
}
```

## 4. `/api/usage/log`

| # | kind | in/out | elapsed | cost |
|---|---|---|---|---|
| 1 | model_call | 180 / 4 | 426ms | ¥0.000392 |
| 2 | tool (`Write`, success) | — | 53ms | — |
| 3 | model_call | 180 / 24 | 3ms | ¥0.000552 |
| 4 | model_call | 180 / 3 | 332ms | ¥0.000384 |

## 5. 账本文件

```
PS C:\...\ch13> (Get-Item .\logs\usage.jsonl).Length
709
PS C:\...\ch13> (Get-Content .\logs\usage.jsonl -Encoding UTF8).Count
4
```

4 行，709 字节。逐行 `ConvertFrom-Json` 全部通过。

## 6. 界面面板

```
模型调用      3
工具调用      1
输入 tokens   540
输出 tokens   31
缓存 tokens   0
成本          ¥0.0013

✓ Write  53ms
```

`✓ Write 53ms` 这一行的时间线，直接把"哪一步慢"落到具体工具上。

![第13章 成本与用量面板：3 次模型调用、1 次工具、¥0.0013](screenshots/01-ch13-usage-panel.png)

## 7. 异常与处置

| # | 现象 | 定位 | 处置 |
|---|---|---|---|
| 1 | `Start-Process` 起不来、日志 0 字节 | stdout 重定向把进程挂住 | 改后台任务 + 绝对路径 |
| 2 | `.\main.py` 找不到文件 | 工作目录不在 `ch13` | 用绝对路径 |
| 3 | 3ms 那条像异常 | `mock` 本身不耗时 | 看 `elapsed_ms` 合计与 `slowest` |
| 4 | `tool_calls=1` 与卡片数不符 | 计数按记录条数，卡片按帧渲染 | 先定口径再比数 |

## 8. 结果分析

* **旁听式记账**：`UsageSession._emit` 里 `super()._emit(...)` 之后 `recorder.observe(...)`，主流程零改动，`try/except` 兜住记账异常。
* **账能对上**：540/31 与 ¥0.001328 手算一致，`price` 随接口一起返回，谁都能复算。
* **三个诊断字段**：`elapsed_ms`（总耗时）、`slowest`（最慢单条）、`failed_tools`（失败工具），把"为什么慢/为什么坏"变成可查的字段。
* **JSONL 的好处**：追加写、单行损坏不影响其余、`tail` 可直读；709 字节的账本一眼能看完。
