# 第 12 章运行记录

> 时间：2026-12-30 08:20 起
> 机器：Windows / PowerShell 7 + Edge；`MOCK=1`；8012（主）、8013（慢速，`MOCK_DELAY=0.25`）
> 目录：`C:\Users\<your-username>\mini-workbuddy\code\ch12`

## 1. 起服务

```
PS C:\...\ch12> $env:MOCK = "1"; $env:PORT = "8012"
PS C:\...\ch12> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
INFO:     Started server process [17308]
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8012 (Press CTRL+C to quit)
```

慢速实例：

```
PS C:\...\ch12> $env:MOCK = "1"; $env:MOCK_DELAY = "0.25"; $env:PORT = "8013"
PS C:\...\ch12> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
ERROR:    [Errno 10048] error while attempting to bind on address ('127.0.0.1', 8013)
```

批注：8013 已被先前起的实例占用，新进程退出，老实例继续可用。

## 2. 允许一次（8012）

发：`帮我写文件，建个 notes.md`

```
REQUIRE_USER_CONFIRM   tool_calls[0] = {id: "call_2", name: "Write", input: {...notes.md...}}
confirm_required
```

界面点「允许一次」→ `POST /api/confirm decision=allow`：

```
TOOL_RESULT_START       call_2 / Write
TOOL_RESULT_TEXT_DELTA  "Successfully wrote 41 bytes to ...\notes.md"
TOOL_RESULT_END         state: "success"
MODEL_CALL_START        第二次
TEXT_BLOCK_DELTA …
REPLY_END               finished_reason: "completed"
done
```

```
PS C:\...\ch12> Get-ChildItem .\sandbox | Select-Object Name, Length, LastWriteTime
notes.md   41   2026/12/30 8:28:41
```

![第12章 允许一次之后：notes.md 41 字节、时间戳为当下](screenshots/03-ch12-allow-done.png)

## 3. 拒绝（8012，新会话）

```
TOOL_RESULT_TEXT_DELTA  "tool \"Write\" is denied"
TOOL_RESULT_END         state: "denied"
REPLY_END               finished_reason: "completed"
done
```

`notes.md` 的 `LastWriteTime` 保持 `8:28:41`，未变。

![第12章 拒绝之后：state=denied，文件未变](screenshots/04-ch12-deny-done.png)

## 4. 提问（8012，新会话）

发：`这三张截图选哪个先拍？`

界面弹「需要你回答」，三个选项；点「确认弹窗」：

```
TOOL_RESULT_TEXT_DELTA  "用户对「这三张截图先拍哪一张？」的回答：确认弹窗"
TOOL_RESULT_END         state: "success"   tool_call_id: "ask_1"
REPLY_END               finished_reason: "completed"
done
```

![第12章 ask_user 形成的选择题弹窗](screenshots/01-ch12-ask-modal.png)

![第12章 提交答案后，答案原样回填进工具结果](screenshots/02-ch12-ask-answered.png)

## 5. 回复进行中中断（8013）

```
PS C:\...\ch12> $sid = (Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8013/api/sessions').session_id
PS C:\...\ch12> $sid
91f24a42af64
PS C:\...\ch12> $body = @{ session_id = $sid; text = "你好，介绍一下你自己" } | ConvertTo-Json -Compress
PS C:\...\ch12> Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8013/api/chat' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($body))
PS C:\...\ch12> Start-Sleep -Milliseconds 400
PS C:\...\ch12> $ib = @{ session_id = $sid } | ConvertTo-Json -Compress
PS C:\...\ch12> Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8013/api/interrupt' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($ib))
ok   note
--   ----
True 已取消本次回复
```

抓尾部帧：

```
PS C:\...\ch12> Get-Content "$env:TEMP\int.txt" -Encoding UTF8 | Select-String -Pattern 'REPLY_END|error|done'
event: REPLY_END
data: {"type": "REPLY_END", "reply_id": "131ffaff4b0d497f819020b5d5a78ee", "block_id": null, "ts": 1798591390.76, "finished_reason": "interrupted"}
event: done
```

批注：400ms 就动手，模型还在吐字，`finished_reason` 变成 `interrupted` 而不是 `completed`，说明这一刀砍在跑动中的任务上。

![第12章 跑动中调用 interrupt，返回已取消本次回复](screenshots/05-ch12-interrupt-running.png)

## 6. 确认挂起时中断（8013，新会话）

```
REQUIRE_USER_CONFIRM  →  confirm_required     （流停在这里）
POST /api/interrupt   →  {"ok": true, "note": "已放弃本次确认"}
TOOL_RESULT_END       state: "interrupted"
REPLY_END             finished_reason: "interrupted"
```

批注：`note` 与第 5 节不同，正是两条分支的区分标志。

![第12章 确认挂起时中断：state=interrupted](screenshots/06-ch12-interrupt-pending.png)

## 7. 异常与处置

| # | 现象 | 定位 | 处置 |
|---|---|---|---|
| 1 | 起服务报 `Errno 10048` | 端口已被占用 | 复用老实例或换端口 |
| 2 | 卡片名显示 `tool` | 假模型不发 `TOOL_CALL_START` | 不改前端，换真模型即正常 |
| 3 | 右栏"工具调用"为 0 | 同上，计数只在 `TOOL_CALL_START` 里 +1 | 同上 |
| 4 | 正文每 8 字断行、`TEXT_BLOCK_START/END` 各 8 次 | 假模型每片新建 `ChatResponse` | 同上 |
| 5 | `denied` 被当成失败 | 只看 `state` 一个字段 | 四值区分：success/denied/interrupted/error |
| 6 | 点停止没反应 | 默认 0.05s 一轮已跑完 | 用 `MOCK_DELAY=0.25` 的 8013 |

## 8. 结果分析

* **一条通道三种交互**：权限确认、提问、拒绝全走 `/api/confirm`，差异只在 `decision` 和 `input`。
* **挂起靠字段、唤醒靠 resume**：`confirm_pending` 非空 → 这轮不算完；`start_resume` 起新流程 → `REPLY_END` 晚一拍。
* **中断两条分支**：有挂起发 `UserInterruptEvent`（已放弃本次确认），无挂起 `task.cancel()`（已取消本次回复）。`note` 文案就是判据。
* **`state` 四值**：`success` / `denied` / `interrupted` / `error`，前面三个都算"正常结局"，都会等来 `done`。
* **假模型的形状**决定了界面上几处看着像 bug 的现象，换真模型即消失。
