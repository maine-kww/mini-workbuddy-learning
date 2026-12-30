# 第 10 章实操回执与批改记录

> 记录日期：2026-12-29
> 环境：Windows + PowerShell 7，`MOCK=1` 假模型，端口 8848

## 一、操作任务单

### 任务 1：装 fastapi，并验证版本

```powershell
uv pip install --python "C:\Users\<your-username>\.venv\Scripts\python.exe" fastapi
C:\Users\<your-username>\.venv\Scripts\python.exe -c "import fastapi, uvicorn; print(fastapi.__version__, uvicorn.__version__)"
```

成功判据：打印出两个版本号，且没有 `No module named pip`。

### 任务 2：起服务（窗口 A）

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch10'
$env:MOCK = "1"
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

成功判据：`Uvicorn running on http://127.0.0.1:8848`，且窗口不返回提示符。

### 任务 3：建会话 + 发问（窗口 B）

```powershell
$SID = (Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/sessions').session_id
$SID
$body = @{ session_id = $SID; text = "你好" } | ConvertTo-Json -Compress
Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/chat' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($body))
```

成功判据：`$SID` 是 12 位十六进制；`/api/chat` **立刻**返回 `ok: True`（不是等 1 秒）。

### 任务 4：抓流 + 续传（窗口 C）

```powershell
& C:\Windows\System32\curl.exe -N -s --max-time 5 -o "$env:TEMP\head.txt" "http://127.0.0.1:8848/api/stream/${SID}?last_event_id=0"
Get-Content "$env:TEMP\head.txt" -Encoding UTF8 -TotalCount 40
& C:\Windows\System32\curl.exe -N -s --max-time 5 -o "$env:TEMP\tail.txt" "http://127.0.0.1:8848/api/stream/${SID}?last_event_id=15"
Get-Content "$env:TEMP\tail.txt" -Encoding UTF8
```

成功判据：`head.txt` 从 `id: 1` 开始；`tail.txt` 第一条是 `id: 16`。

### 任务 5：确认流程

在任务 3 的发问里换成含"写文件"的句子，看到 `REQUIRE_USER_CONFIRM` + `confirm_required` 停住（无 `done`），再：

```powershell
$cbody = @{ session_id = $SID; tool_call_id = "call_2"; decision = "allow" } | ConvertTo-Json -Compress
Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/confirm' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($cbody))
```

成功判据：`TOOL_RESULT_END state=success` 之后接第二次 `MODEL_CALL_START`，最后 `REPLY_END` + `done`；`sandbox\note.md` 出现且时间戳为当下。

## 二、实际执行回执

### 回执 1：`pip` 不存在，改用 uv 装（截图 01、02）

```
PS C:\Users\<your-username>> C:\Users\<your-username>\.venv\Scripts\python.exe -m pip install fastapi
C:\Users\<your-username>\.venv\Scripts\python.exe: No module named pip
```

改用 uv：

```
Resolved 12 packages in 0.62s
Prepared 6 packages in 1.21s
Installed 6 packages in 0.39s
 + fastapi==0.170.1
 + uvicorn==0.57.0
 ...
```

批注：失败原因是 venv 由 uv 创建，`Scripts` 里没有 `pip.exe`、`python -m pip` 也报不存在。这不是装坏了，是 uv 的默认取舍。后续所有安装都走 `uv pip install --python "<venv python>"`。

### 回执 2：服务起在 8848（截图 03）

```
INFO:     Started server process [9156]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8848 (Press CTRL+C to quit)
```

批注：`MOCK=1` 生效的间接证据是后面所有 `MODEL_CALL_*` 帧里 `model_name` 都是 `mock`。

### 回执 3：发问立刻返回（截图 05、06）

```
PS C:\...\ch10> $SID = (Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/sessions').session_id
PS C:\...\ch10> $SID
53d4f9d6c0b0

PS C:\...\ch10> Invoke-RestMethod -Method Post -Uri '.../api/chat' -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($body))

ok    session_id
--    ----------
True  53d4f9d6c0b0
```

批注：这是本章最关键的观察点。`ok True` 在 1 秒内就回来了，而此刻模型还在后面慢慢吐字——说明请求线程和生成任务已经分开。

### 回执 4：19 帧，头尾都对（截图 08、07）

开头：

```
id: 1
event: REPLY_START
data: {"type": "REPLY_START", "reply_id": "...", "block_id": null, "ts": 1798536311.7}

id: 2
event: HINT_BLOCK
data: {"type": "HINT_BLOCK", "hint": "<current-time>2026-12-29T09:27:06</current-time>", ...}

id: 3
event: MODEL_CALL_START
data: {"type": "MODEL_CALL_START", "model_name": "mock", ...}
```

结尾：

```
id: 15
event: TEXT_BLOCK_DELTA
data: {"type": "TEXT_BLOCK_DELTA", "block_id": "blk_1", "delta": "。"}

id: 16
event: TEXT_BLOCK_END
data: {"type": "TEXT_BLOCK_END", "block_id": "blk_1"}

id: 17
event: MODEL_CALL_END
data: {"type": "MODEL_CALL_END", "input_tokens": 120, "output_tokens": 8, ...}

id: 18
event: REPLY_END
data: {"type": "REPLY_END", "finished_reason": "completed"}

id: 19
event: done
data: {"type": "done", "session_id": "53d4f9d6c0b0"}
```

批注：帧号 1..19 连续无跳号；`HINT_BLOCK` 里的时间是 UTC（09:27:06），换算到北京时间 17:27，和操作时刻吻合。`TEXT_BLOCK_DELTA` 共 8 帧、每片不超过 8 字，与 `mock_model.py` 的 `chunk_size=8`、`delay=0.05` 相合。

### 回执 5：续传从 16 开始（截图 07 的另一半/`tail.txt`）

```
id: 16
event: TEXT_BLOCK_END
...
id: 19
event: done
data: {"type": "done", "session_id": "53d4f9d6c0b0"}
```

批注：请求带 `last_event_id=15`，回来的第一帧是 16，**没有**从 1 重放，`subscribe(from_seq=15)` 的过滤生效。注意 `head.txt` 里的 id:8-10 与 `tail.txt` 开头是重叠的——那是两次 curl 各自的抓取范围，不是服务端重复。

### 回执 6：确认停住，不发 `done`（截图 09）

```
id: 20
event: REPLY_START
data: {"type": "REPLY_START", "reply_id": "..."}

id: 21
event: MODEL_CALL_START
data: {"type": "MODEL_CALL_START", "model_name": "mock", ...}

id: 22
event: MODEL_CALL_END
data: {"type": "MODEL_CALL_END", "input_tokens": 120, "output_tokens": 24, ...}

id: 23
event: REQUIRE_USER_CONFIRM
data: {"type": "REQUIRE_USER_CONFIRM", "tool_calls": [{"id": "call_2", "name": "Write", "input": {"file_path": "C:\\...\\ch10\\sandbox\\note.md", "content": "# 第 10 章事件流验证\n..."}}]}

id: 24
event: confirm_required
data: {"type": "confirm_required", "session_id": "53d4f9d6c0b0", "reply_id": "..."}
```

批注：两个"要确认"的帧性质不同——`REQUIRE_USER_CONFIRM` 是框架吐的、带完整参数；`confirm_required` 是后端自造的、只负责让界面弹框。24 之后流就静了，`done` 没来，这正是 `finally` 里 `if self.confirm_pending is not None` 那条分支。

### 回执 7：同意后文件真的写进去（截图 10）

```
id: 25
event: TOOL_RESULT_START
data: {"type": "TOOL_RESULT_START", "tool_call_id": "call_2", "name": "Write"}

id: 26
event: TOOL_RESULT_TEXT_DELTA
data: {"type": "TOOL_RESULT_TEXT_DELTA", "tool_call_id": "call_2", "delta": "Successfully wrote ..."}

id: 27
event: TOOL_RESULT_END
data: {"type": "TOOL_RESULT_END", "tool_call_id": "call_2", "state": "success"}

id: 28
event: MODEL_CALL_START
...
```

沙箱核对：

```
PS C:\...\ch10> Get-ChildItem .\sandbox

    目录: C:\...\ch10\sandbox

Mode   LastWriteTime        Length Name
----   -------------        ------ ----
-a---  2026/12/29 17:41:05     36 note.md
```

批注：三条判据同时成立——`state: success`、文件出现、时间戳是操作当时。对比 `note.old.md` 仍是 `2026/12/15 13:36:31`，证明这次是新写入而不是旧文件被误认为成功。

### 回执 8：反向验证——文件已存在就写不进去

```
id: 26
event: TOOL_RESULT_TEXT_DELTA
data: {"type": "TOOL_RESULT_TEXT_DELTA", "tool_call_id": "call_2", "delta": "Error: File C:\\...\\sandbox\\note.md exists but has not been read yet. You must read the file first before writing to it."}

id: 27
event: TOOL_RESULT_END
data: {"type": "TOOL_RESULT_END", "tool_call_id": "call_2", "state": "error"}
```

批注：这次是助手自己踩的坑——`note.md` 是 12/15 就在的老文件，本章 agent 只挂了 `Write()` 没有 `Read`，守卫直接拒绝。改名：

```
PS C:\...\ch10> Rename-Item -Path .\sandbox\note.md -NewName 'note.old.md'
Rename-Item : 无法重命名指定的目标，因为该目标表示路径或设备名称。
```

```
PS C:\...\ch10> Rename-Item -Path C:\...\ch10\sandbox\note.md -NewName note.old.md
PS C:\...\ch10> Get-ChildItem .\sandbox
-a---  2026/12/15 13:36:31     36 note.old.md
```

批注：相对路径 `.\sandbox\note.md` 那次报"路径或设备名称"，是因为工作目录没在 `ch10`；换成绝对路径就好了。移走之后重演一次，才有回执 7。

### 回执 9：重复帧（代码级缺陷）

```
id: 29
event: TEXT_BLOCK_DELTA
...
id: 30
event: TEXT_BLOCK_DELTA
...
id: 29
event: TEXT_BLOCK_DELTA
...
id: 30
event: TEXT_BLOCK_DELTA
...
```

批注：同一次抓取里 29、30 各出现两遍。根因在 `runtime.py` 第 168-173 行：`subscribers.append(queue)` 在补历史之前，补历史与实时队列之间存在重叠窗口。规避办法是先等这一轮跑完再订阅。

### 回执 10：验证页把同一段话显示了两份（截图 04、11）

页面 `static/index.html`：输入一句、点发送，文字流完后自己又从头流了一遍，正文变成两份。

批注：这是 `EventSource` 自动重连 + 服务端从头重放。第 45 行 `new EventSource('/api/stream/${sessionId}')` 不带 `last_event_id`；第 59 行 `log.textContent += delta` 累加。`done` 后连接被关，浏览器视为断线并重连，重放的第一帧又开始 +=。

## 三、批改结论

| 任务 | 结论 | 说明 |
|---|---|---|
| 1 装 fastapi | 通过（换了装法） | uv 环境无 pip，`uv pip install --python` 正确 |
| 2 起服务 | 通过 | 8848 常驻，`MOCK=1` 生效 |
| 3 建会话 + 发问 | 通过 | 12 位 id；`/api/chat` 秒回 |
| 4 抓流 + 续传 | 通过 | 1..19 连续；`last_event_id=15` → 从 16 起 |
| 5 确认流程 | 通过 | 停住无 `done` → 同意 → `state=success` + 文件时间戳为当下 |

本章有两处**代码本身的**缺陷（不是操作错）：

1. `runtime.py` 第 168-173 行，补历史与实时队列重叠，29/30 帧重复。前端记住最大 seq 即可规避。
2. `static/index.html` 第 45 行不带 `last_event_id` + 第 59 行 `+=`，`EventSource` 重连导致整轮重放。第 11 章改成手写 `fetch` + 记最大 seq 解决。

两处都不是"我做错了"，写进笔记是为了后面几章能对上号。
