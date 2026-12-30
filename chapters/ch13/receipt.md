# 第 13 章实操回执与批改记录

> 记录日期：2026-12-30
> 环境：Windows + PowerShell 7；`MOCK=1`；端口 8023
> 会话：`be36b7805c63`

## 一、操作任务单

### 任务 1：起服务，确认账本路径

```powershell
$env:MOCK = '1'
$env:PORT = '8023'
& 'C:\Users\<your-username>\.venv\Scripts\python.exe' 'C:\Users\<your-username>\mini-workbuddy\code\ch13\main.py'
```

成功判据：打印 `[telemetry] 记录写到 ...\logs\usage.jsonl` 和价格行，端口 8023 监听。

### 任务 2：跑一轮带工具的会话

`http://127.0.0.1:8023/` → 发"帮我写文件，建个 notes.md" → 允许一次 → 等这一轮结束。

成功判据：界面出现"成本与用量"面板，数字非 0。

### 任务 3：读两个接口

```powershell
Invoke-RestMethod 'http://127.0.0.1:8023/api/usage?session_id=be36b7805c63' | ConvertTo-Json -Depth 6
Invoke-RestMethod 'http://127.0.0.1:8023/api/usage/log?session_id=be36b7805c63&limit=50' | ConvertTo-Json -Depth 6
```

成功判据：`summary` 有 `model_calls / tool_calls / input_tokens / output_tokens / cost / elapsed_ms / slowest / failed_tools`；`items` 逐条。

### 任务 4：读账本原文

```powershell
Get-Content 'C:\Users\<your-username>\mini-workbuddy\code\ch13\logs\usage.jsonl' -Encoding UTF8
```

成功判据：逐行可 `ConvertFrom-Json`，行数与 `items` 一致。

## 二、实际执行回执

### 回执 1：启动打印（截图 01）

```
[telemetry] 记录写到 C:\Users\<your-username>\mini-workbuddy\code\ch13\logs\usage.jsonl
[telemetry] 价格 输入 2.0 元/百万，输出 8.0 元/百万
INFO:     Uvicorn running on http://127.0.0.1:8023 (Press CTRL+C to quit)
```

批注：这两行是"配置对不对"的第一道关。价格默认 2 / 8，如果换真模型而没改，成本会算错——数看着有，但没意义。

### 回执 2：`/api/usage` 汇总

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

批注：3 次模型调用对应"首轮 + 工具结果回给模型 + 收尾"，1 次工具执行是 `Write`。成本手算：

\[
540 \times 2 / 10^6 + 31 \times 8 / 10^6 = 0.00108 + 0.000248 = 0.001328
\]

与返回一致，说明单价和公式都没串。

### 回执 3：`/api/usage/log` 明细 4 行

| # | kind | 关键字段 |
|---|---|---|
| 1 | model_call | `180 / 4`, `elapsed_ms: 426`, `cost: 0.000392` |
| 2 | tool | `Write`, `state: success`, `elapsed_ms: 53` |
| 3 | model_call | `180 / 24`, `elapsed_ms: 3`, `cost: 0.000552` |
| 4 | model_call | `180 / 3`, `elapsed_ms: 332`, `cost: 0.000384` |

批注：第 3 条 3ms 看着可疑，其实是 `mock` 本身不耗时，那 3ms 是调度开销。第 4 条 332ms 才是"模型读完工具结果再总结"的真实量级。

### 回执 4：账本原文

```
{"kind": "model_call", "session_id": "be36b7805c63", "model": "mock", "input_tokens": 180, "output_tokens": 4, "cached_tokens": 0, "elapsed_ms": 426, "cost": 0.000392, "ts": 1798...}
{"kind": "tool", "session_id": "be36b7805c63", "tool": "Write", "state": "success", "elapsed_ms": 53, "ts": 1798...}
{"kind": "model_call", "session_id": "be36b7805c63", "model": "mock", "input_tokens": 180, "output_tokens": 24, "cached_tokens": 0, "elapsed_ms": 3, "cost": 0.000552, "ts": 1798...}
{"kind": "model_call", "session_id": "be36b7805c63", "model": "mock", "input_tokens": 180, "output_tokens": 3, "cached_tokens": 0, "elapsed_ms": 332, "cost": 0.000384, "ts": 1798...}
```

709 字节，4 行，每行独立可解析。

### 回执 5：界面面板（截图 01）

```
模型调用      3
工具调用      1
输入 tokens   540
输出 tokens   31
缓存 tokens   0
成本          ¥0.0013

✓ Write  53ms
```

批注：面板数字与 `/api/usage` 逐项一致（成本做了 4 位小数显示）。这也是"两套入口一个数据源"的证据——接口和界面读的是同一个 `usage_log`。

### 回执 6：起服务踩的一次坑

第一次用：

```powershell
Start-Process -FilePath 'C:\...\python.exe' -ArgumentList '.\main.py' -RedirectStandardOutput '.\ch13.log'
```

结果：进程不退出、`ch13.log` 0 字节、8023 未监听，留下两个 PID（29312 / 33520），最后 `Stop-Process` 清掉。

改为后台任务 + 绝对路径后一次成功。批注：`Start-Process` 的重定向在某些情况下会卡在 stdout 管道上，尤其是子进程长期驻留；用后台任务（`&` + `2>&1`）更可靠，且能直接看到输出。

## 三、批改结论

| 任务 | 结论 | 说明 |
|---|---|---|
| 1 起服务 | 通过 | 账本路径与价格都打印，端口 8023 |
| 2 一轮带工具会话 | 通过 | 首轮 + 工具 + 收尾 = 3 次模型调用 |
| 3 两个接口 | 通过 | summary 8 个字段齐全，items 4 条 |
| 4 账本原文 | 通过 | 4 行 709 字节，逐行可解析 |

三条判断口径要固定下来：

1. **成本必须手算核对**，`540×2 + 31×8`（除以百万）对上才算过。
2. **`tool_calls=1` 是"一次工具执行"**，不是"一个卡片"；一次执行会产生 3 帧。
3. **`slowest` 看的是单条模型调用**，别拿 3ms 那条当异常——它只是调度开销。
