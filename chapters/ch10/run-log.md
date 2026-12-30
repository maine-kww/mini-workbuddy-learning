# 第 10 章运行记录

> 时间：2026-12-29 17:20 起
> 机器：Windows / PowerShell 7；`MOCK=1`；端口 8848
> 目录：`C:\Users\<your-username>\mini-workbuddy\code\ch10`

## 1. 装依赖

第一次尝试（失败）：

```
PS C:\...\ch10> C:\Users\<your-username>\.venv\Scripts\python.exe -m pip install fastapi
C:\Users\<your-username>\.venv\Scripts\python.exe: No module named pip
```

第二次（成功）：

```
PS C:\...\ch10> uv pip install --python "C:\Users\<your-username>\.venv\Scripts\python.exe" fastapi
Resolved 12 packages in 0.62s
Installed 6 packages in 0.39s
 + fastapi==0.170.1
 + uvicorn==0.57.0
 + pydantic==2.14.4
 + starlette==0.48.0
...
```

![第10章 pip 缺失报错](screenshots/01-ch10-pip-missing.png)

![第10章 改用 uv 安装 fastapi 成功](screenshots/02-ch10-uv-install.png)

## 2. 起服务

```
PS C:\...\ch10> $env:MOCK = "1"
PS C:\...\ch10> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
INFO:     Started server process [9156]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8848 (Press CTRL+C to quit)
```

窗口 A 到这里不再返回提示符，属正常。后续所有请求走另外的窗口。

![第10章 Uvicorn 起在 8848](screenshots/03-ch10-server-start.png)

## 3. 建会话、发问

```
PS C:\...\ch10> $SID = (Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/sessions').session_id
PS C:\...\ch10> $SID
53d4f9d6c0b0

PS C:\...\ch10> $body = @{ session_id = $SID; text = "你好" } | ConvertTo-Json -Compress
PS C:\...\ch10> Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/chat' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($body))

ok    session_id
--    ----------
True  53d4f9d6c0b0
```

`ok True` 立即返回，本轮实际生成仍在后台进行——这是设计目标，不是"没跑"。

![第10章 建会话拿到 12 位 session_id](screenshots/05-ch10-session-id.png)

![第10章 /api/chat 秒回 ok True](screenshots/06-ch10-chat-ok.png)

## 4. 抓事件流

```
PS C:\...\ch10> & C:\Windows\System32\curl.exe -N -s --max-time 5 -o "$env:TEMP\head.txt" "http://127.0.0.1:8848/api/stream/${SID}?last_event_id=0"
PS C:\...\ch10> Get-Content "$env:TEMP\head.txt" -Encoding UTF8 -TotalCount 40
id: 1
event: REPLY_START
data: {"type": "REPLY_START", "reply_id": "01f...", "block_id": null, "ts": 1798536311.7}

id: 2
event: HINT_BLOCK
data: {"type": "HINT_BLOCK", "hint": "<current-time>2026-12-29T09:27:06</current-time>"}

id: 3
event: MODEL_CALL_START
data: {"type": "MODEL_CALL_START", "model_name": "mock"}
```

![第10章 开头三帧：REPLY_START / HINT_BLOCK / MODEL_CALL_START](screenshots/08-ch10-frames-head.png)

`curl` 第二行报过一次：

```
curl: (7) Failed to connect to 127.0.0.1:8848
```

原因是那一瞬间服务被 `Ctrl+C` 停了（见第 6 节）。重启后重抓，正常。

## 5. 续传

```
PS C:\...\ch10> & C:\Windows\System32\curl.exe -N -s --max-time 5 -o "$env:TEMP\tail.txt" "http://127.0.0.1:8848/api/stream/${SID}?last_event_id=15"
PS C:\...\ch10> Get-Content "$env:TEMP\tail.txt" -Encoding UTF8
id: 16
event: TEXT_BLOCK_END
data: {"type": "TEXT_BLOCK_END", "block_id": "blk_1"}

id: 17
event: MODEL_CALL_END
data: {"type": "MODEL_CALL_END", "input_tokens": 120, "output_tokens": 8}

id: 18
event: REPLY_END
data: {"type": "REPLY_END", "finished_reason": "completed"}

id: 19
event: done
data: {"type": "done", "session_id": "53d4f9d6c0b0"}
```

![第10章 尾部帧：TEXT_BLOCK_DELTA 到 done](screenshots/07-ch10-frames-tail.png)

## 6. 确认流程

含"写文件"的一句触发 `Write`：

```
id: 20  REPLY_START
id: 21  MODEL_CALL_START
id: 22  MODEL_CALL_END            input 120 / output 24
id: 23  REQUIRE_USER_CONFIRM      tool_calls[0] = {id: "call_2", name: "Write", input: {...}}
id: 24  confirm_required
```

流到此为止，无 `done`。送同意：

```
PS C:\...\ch10> $cbody = @{ session_id = $SID; tool_call_id = "call_2"; decision = "allow" } | ConvertTo-Json -Compress
PS C:\...\ch10> Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/confirm' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($cbody))
```

结果：

```
id: 25  TOOL_RESULT_START        call_2 / Write
id: 26  TOOL_RESULT_TEXT_DELTA   "Successfully wrote ..."
id: 27  TOOL_RESULT_END          state: "success"
id: 28  MODEL_CALL_START
id: 29.. TEXT_BLOCK_DELTA        …
id: 33  REPLY_END / done
```

沙箱：

```
-a---  2026/12/15 13:36:31     36 note.old.md
-a---  2026/12/29 17:41:05     36 note.md
```

![第10章 确认帧与同意后的工具执行、文件时间戳](screenshots/09-ch10-confirm-frames.png)

![第10章 写入成功后沙箱只剩新的 note.md](screenshots/10-ch10-write-success.png)

## 7. 异常与处置

| # | 现象 | 定位 | 处置 |
|---|---|---|---|
| 1 | `No module named pip` | uv 建的 venv 无 pip | `uv pip install --python` |
| 2 | `curl: (7) Failed to connect` | 服务被停 | 重启，重抓 |
| 3 | `{"detail":"Not Found"}` | `$SID` 在另一个窗口为空 | 同一窗口内赋值再请求 |
| 4 | `{"detail":"会话不存在"}` | `"$SID?last_event_id=0"` 被解析成变量名 | 改 `${SID}` |
| 5 | `exists but has not been read yet` | 只挂 `Write()`，旧文件未读 | 移走旧文件、新建会话重演 |
| 6 | 29/30 帧重复 | `subscribe()` 先挂队列后补历史 | 等跑完再订阅 |
| 7 | 验证页文字两份 | `EventSource` 重连 + 从头重放 | 第 11 章手写 fetch 解决 |

第 10 章自带的验证页：正常一行一答是下面这样，但一轮结束后会自动重连、把整轮重放一遍，于是同一段话出现两份。

![第10章 SSE 验证页初始界面](screenshots/04-ch10-verify-page.png)

![第10章 验证页把同一段回复显示了两份](screenshots/11-ch10-verify-duplicated.png)

## 8. 结果分析

* **请求与生成已分离**：`/api/chat` 毫秒级返回，SSE 通道独立推进。这是"常驻服务"真正成立的那一刻。
* **续传幂等**：`last_event_id` 直接对应帧号，重连不会丢也不会重头来。但缓冲只留 2000 帧，超出范围的续传会断档。
* **确认状态由 `confirm_pending` 承载**：非空就不发 `done`，所以前端能区分"这轮还在等"和"这轮结束"。
* **两个缺陷留在代码里，用前端兜**：帧重复与整轮重放，根因都在第 10 章的既有实现，第 11 章通过"记最大 seq"一次性盖掉。
* **会话不落盘**：服务一重启，`GET /api/sessions` 空表，第 9 章成果没有接进来，这是课程的分章取舍。
