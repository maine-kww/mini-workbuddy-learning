# 第 12 章实操回执与批改记录

> 记录日期：2026-12-30
> 环境：Windows + PowerShell 7 + Edge；`MOCK=1`；主端口 8012，中断演示 8013（`MOCK_DELAY=0.25`）

## 一、操作任务单

### 任务 1：换端口起两个实例

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch12'
$env:MOCK = "1"; $env:PORT = "8012"
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

慢速实例（另开窗口）：

```powershell
$env:MOCK = "1"; $env:MOCK_DELAY = "0.25"; $env:PORT = "8013"
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

成功判据：两个端口都在监听，且都不报 `Errno 10048`。

### 任务 2：允许一次

`http://127.0.0.1:8012/` → 发"帮我写文件，建个 notes.md" → 弹框 → **允许一次**。

成功判据：`TOOL_RESULT_END state=success`；`ch12\sandbox\notes.md` 出现、41 字节、时间戳是当下。

### 任务 3：拒绝

新会话发同一句 → 弹框 → **拒绝**。

成功判据：`TOOL_RESULT_END state=denied`、正文含 `tool "Write" is denied`、文件不变、**没有 `error` 帧**、最后有 `done`。

### 任务 4：提问

新会话发"这三张截图选哪个先拍？" → 弹"需要你回答" → 选"确认弹窗" → 提交。

成功判据：`TOOL_RESULT_TEXT_DELTA` 里出现"用户对「…」的回答：确认弹窗"，`state=success`，`tool_call_id=ask_1`。

### 任务 5：回复进行中中断

在 8013 发长句，趁吐字时点停止（或 `POST /api/interrupt`）。

成功判据：`REPLY_END finished_reason=interrupted` + `done`，无 `error`。

### 任务 6：确认挂起时中断

在弹着确认框的时候点停止 / 调 `/api/interrupt`。

成功判据：返回 `"已放弃本次确认"`；随后 `TOOL_RESULT_END state=interrupted`、`REPLY_END interrupted`。

## 二、实际执行回执

### 回执 1：8012 常驻，8013 起初抢不到端口

```
INFO:     Uvicorn running on http://127.0.0.1:8012 (Press CTRL+C to quit)
```

8013 那次：

```
ERROR:    [Errno 10048] error while attempting to bind on address ('127.0.0.1', 8013):
          通常每个套接字地址(协议/网络地址/端口)只允许使用一次。
INFO:     Waiting for application shutdown.
INFO:     Application shutdown complete.
```

批注：这是"第二个 8013 绑不上"，不是"8013 坏了"。先前起的那一个还在服务，界面照常能开。判据是 `Get-NetTCPConnection -LocalPort 8013` 有没有监听，而不是新窗口有没有报错。

### 回执 2：允许一次，文件真的出现（截图 03）

```
TOOL_RESULT_START       call_2 / Write
TOOL_RESULT_TEXT_DELTA  "Successfully wrote 41 bytes to ...\ch12\sandbox\notes.md"
TOOL_RESULT_END         state: "success"
REPLY_END               finished_reason: "completed"
done
```

```
PS C:\...\ch12> Get-ChildItem .\sandbox
Mode   LastWriteTime         Length Name
----   -------------         ------ ----
-a---  2026/12/30 8:28:41      41 notes.md

PS C:\...\ch12> Get-Content .\sandbox\notes.md
# 待办
- 补第 12 章
- 截三张图
```

批注：三条判据同时成立——`state=success`、文件出现、时间戳是 8:28:41。内容与假模型模板一致，41 字节。

### 回执 3：拒绝，文件不动（截图 04）

```
TOOL_RESULT_TEXT_DELTA  "tool \"Write\" is denied"
TOOL_RESULT_END         state: "denied"
REPLY_END               finished_reason: "completed"
done
```

批注：`denied` 不是 `error`。这一轮正常收尾，`done` 照常到；沙箱文件的 `LastWriteTime` 没有变化。误判成失败的代价是：你会去查前端为什么"没反应"，其实是后端按规则拒绝了。

### 回执 4：提问，答案原样回填（截图 01、02）

弹框标题「需要你回答」，问题「这三张截图先拍哪一张？」，三个选项：确认弹窗 / 选择题弹窗 / 中断后的界面。选"确认弹窗"之后：

```
TOOL_RESULT_TEXT_DELTA  "用户对「这三张截图先拍哪一张？」的回答：确认弹窗"
TOOL_RESULT_END         state: "success"   tool_call_id: "ask_1"
```

批注：答案走的是 `/api/confirm` 的 `input` 字段——`args.update(body.input)` 覆盖掉原参数，`ask_user` 拿到的就是用户点的那个选项。这一条同时证明了 `input` 通道是通的，第 12 章两种交互其实是一套机制。

### 回执 5：回复进行中中断（截图 05）

命令行走的是 `/api/interrupt`：

```
PS C:\...\ch12> $ib = @{ session_id = $sid } | ConvertTo-Json -Compress
PS C:\...\ch12> Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8013/api/interrupt' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($ib))
ok   note
--   ----
True 已取消本次回复
```

流里最后的帧：

```
event: REPLY_END
data: {"type": "REPLY_END", "finished_reason": "interrupted"}
event: done
```

批注：`note` 回的是"已取消本次回复"——说明走的是 `task.cancel()` 那条分支，当时没有挂起的确认。`REPLY_END.finished_reason` 从 `completed` 变成 `interrupted`，是这一条最可靠的判据。

### 回执 6：确认挂起时中断（截图 06）

```
POST /api/interrupt  →  {"ok": true, "note": "已放弃本次确认"}
```

随后：

```
TOOL_RESULT_END   state: "interrupted"
REPLY_END         finished_reason: "interrupted"
```

批注：`note` 的措辞就是分支判据——"已放弃本次确认"对应 `confirm_pending is not None` 那条路，发的是 `UserInterruptEvent`，没有 `cancel()`。"已取消本次回复"才是 `cancel()`。

### 回执 7：确认后有第二次模型调用

允许一次之后的帧序列不是"确认完就结束"，而是：

```
TOOL_RESULT_*  →  MODEL_CALL_START（第二次）  →  TEXT_BLOCK_DELTA…  →  REPLY_END → done
```

批注：工具执行结果要回给模型，模型再说一句总结。这条也解释了为什么 `REPLY_END` 比确认回执晚很多——`start_resume` 起的是新的一段流程。

## 三、批改结论

| 任务 | 结论 | 说明 |
|---|---|---|
| 1 双端起服务 | 通过 | 8012 主用；8013 复用老实例 |
| 2 允许一次 | 通过 | `state=success` + 41B / 8:28:41 |
| 3 拒绝 | 通过 | `state=denied`，无 `error`，文件不变 |
| 4 提问 | 通过 | `ask_1`，答案原样回填 |
| 5 进行中中断 | 通过 | `note`=已取消本次回复，`finished_reason=interrupted` |
| 6 挂起时中断 | 通过 | `note`=已放弃本次确认，`state=interrupted` |

两条需要记住：

1. **四条结局靠 `state` 区分**：`success` / `denied` / `interrupted` / `error`。只有 `error` 是失败，其余三条都该有 `done`。
2. **假模型的两个怪现象不要改前端**：卡片名 `tool`、工具调用计数 0（缺 `TOOL_CALL_START`）；正文每 8 字断行（每片新建 `ChatResponse`）。
