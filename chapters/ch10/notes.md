# 第 10 章学习笔记：后端把事件流出去

## 1. 本章目标

把前九章那个"跑一次就退出"的单脚本，变成一个常驻 HTTP 服务，并且把 Agent 内部发生的事一帧一帧推给浏览器。

具体要站住三件事：

1. 发问这个接口要**立刻返回**，不能等模型跑完
2. 进度通过 SSE 长连接往前端推，连接断了还能续上
3. 危险操作停下来等确认，确认完接着跑同一条回复

本章只做后端和一条 `curl` 验证，界面留给第 11 章。

## 2. 核心概念

### 2.1 五个接口，一个进程

服务跑在 `127.0.0.1:8848`，一共五个接口：

| 接口 | 干什么 |
|---|---|
| `POST /api/sessions` | 新建会话，返回 12 位 session_id |
| `GET /api/sessions` | 会话列表，含 running / 消息数 / 创建时间 |
| `POST /api/chat` | 发一轮，立刻返回 `{"ok": true}` |
| `GET /api/stream/{id}` | SSE 事件流，支持 `?last_event_id=N` 续传 |
| `POST /api/confirm` | 回答一次待确认的调用 |

会话存在进程内存的 `Registry` 字典里，**服务一重启全没**。这是本章和上一章最明显的分工：第 9 章那套落盘方案这里没接。

### 2.2 分界线是那一行 `create_task`

```python
async def start_reply(self, text: str) -> None:
    if self.running:
        raise RuntimeError("上一条回复还没结束")
    self.running = True
    self.task = asyncio.create_task(self._run(UserMsg(name="user", content=text)))
```

`/api/chat` 里 `await session.start_reply(...)` 之后就 `return {"ok": True}`。`await` 拿到的不是"回复完成"，而是"任务已经登记完毕"。

如果写成 `await agent.reply_stream(...)` 把整轮跑完再返回，三个问题会一起回来：代理超时（nginx 默认 60 秒）、用户白屏、并发请求全堵在同一个连接上。

### 2.3 帧的形状

```python
def sse_frame(seq: int, event_type: str, data: dict[str, Any]) -> str:
    payload = json.dumps(data, ensure_ascii=False, default=str)
    return f"id: {seq}\nevent: {event_type}\ndata: {payload}\n\n"
```

三条规矩：

* `id` 是递增序号，续传就靠它
* `data` **必须单行**，`json.dumps(indent=2)` 会破坏 SSE 的分帧
* 每帧以空行结尾，`\n\n` 是分隔符

### 2.4 心跳为什么用 `asyncio.wait`，不用 `wait_for`

```python
done, pending = await asyncio.wait({nxt}, timeout=HEARTBEAT)
if not done:
    yield ": ping\n\n"
```

`asyncio.wait_for(nxt, timeout=...)` 超时时会**取消** `__anext__()`，生成器的 `finally` 立刻跑完，订阅被摘掉——症状是连接在第一帧心跳之后就自己关了。`asyncio.wait` 只是"等一会儿"，超时不碰任务本身。

### 2.5 缓冲 2000 帧，续传靠 `from_seq`

```python
self.seq += 1
self.buffer.append(frame)
if len(self.buffer) > 2000:
    self.buffer = self.buffer[-2000:]
```

订阅时先补历史（`seq > from_seq` 的帧），再跟实时队列。所以 `?last_event_id=15` 只补 16 之后的，不会从第 1 帧重放。缓冲区只留 2000 帧，续传位置早于最老帧时，中间那段就永久丢了。

### 2.6 大写和小写两个"要确认"

| 帧 | 谁发的 | 带什么 |
|---|---|---|
| `REQUIRE_USER_CONFIRM` | 框架 | 完整 `tool_calls`：id、name、input |
| `confirm_required` | 后端自造 | 只有 `session_id` 和 `reply_id` |

这两个不能混。大写的意思是"有个调用卡住了，参数在这"；小写的意思是"去弹框"。后端在 `finally` 里判断：

```python
if self.confirm_pending is not None:
    self._emit("confirm_required", {...})   # 不发 done，也不关订阅
else:
    self._emit("done", {...})
    for queue in self.subscribers:
        queue.put_nowait(None)              # 通知所有订阅者收尾
```

有挂待确认就**不发 `done`**，否则前端会以为这一轮结束了、可以重新发问。

### 2.7 白名单按"界面需要什么"来定

`FORWARD` 一共 19 种事件类型（框架总共 28 种）。漏掉 `TOOL_CALL_DELTA` 或 `TOOL_RESULT_TEXT_DELTA`，界面上的工具参数和返回正文就会缺一块——这两条是为下一章的前端留的。

## 3. 实操环境

* 系统：Windows，PowerShell 7
* Python：`C:\Users\<your-username>\.venv\Scripts\python.exe`（uv 创建，CPython 3.13.7）
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch10`
* uv：`C:\Users\<your-username>\.local\bin\uv.exe`（0.13.0）
* curl：`C:\Windows\System32\curl.exe`
* 模型配置：`code\.env`（`OPENAI_BASE_URL` / `OPENAI_MODEL`），本章全程 `MOCK=1` 走假模型
* 假模型：`mock_model.py`，每片 8 字、每片 `delay=0.05` 秒，一轮约 1 秒

## 4. 实操步骤

### 4.1 装 fastapi

```powershell
uv pip install --python "C:\Users\<your-username>\.venv\Scripts\python.exe" fastapi
C:\Users\<your-username>\.venv\Scripts\python.exe -c "import fastapi, uvicorn; print(fastapi.__version__, uvicorn.__version__)"
```

装到 `fastapi 0.170.1` / `uvicorn 0.57.0`，比课程页的版本新很多。

### 4.2 起服务

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch10'
$env:MOCK = "1"
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

窗口 A 常驻，等到 `Uvicorn running on http://127.0.0.1:8848`。

### 4.3 建会话、发问

```powershell
$SID = (Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/sessions').session_id
$body = @{ session_id = $SID; text = "你好" } | ConvertTo-Json -Compress
$bytes = [Text.Encoding]::UTF8.GetBytes($body)
Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8848/api/chat' -ContentType 'application/json; charset=utf-8' -Body $bytes
```

### 4.4 抓事件流

```powershell
& C:\Windows\System32\curl.exe -N -s --max-time 5 -o "$env:TEMP\head.txt" "http://127.0.0.1:8848/api/stream/${SID}?last_event_id=0"
Get-Content "$env:TEMP\head.txt" -Encoding UTF8 -TotalCount 40
```

### 4.5 续传

```powershell
& C:\Windows\System32\curl.exe -N -s --max-time 5 -o "$env:TEMP\tail.txt" "http://127.0.0.1:8848/api/stream/${SID}?last_event_id=15"
```

### 4.6 确认流程

发一句含"写文件"的话让假模型发起 `Write`，冒出 `REQUIRE_USER_CONFIRM` 和 `confirm_required`；再 `POST /api/confirm` 送同意，看它跑完。

## 5. 运行结果总结

一轮普通问答共 19 帧，帧号连续：

| 帧 | 事件 | 关键字段 |
|---|---|---|
| 1 | `REPLY_START` | `block_id: null` |
| 2 | `HINT_BLOCK` | `hint` 里含 `<current-time>`（UTC，换算北京时间正好是发问那一刻） |
| 3 | `MODEL_CALL_START` | `model_name: "mock"` |
| 8-15 | `TEXT_BLOCK_DELTA` | 同一个 `block_id`，`delta` 每片 8 字以内 |
| 16 | `TEXT_BLOCK_END` | 关闭该块 |
| 17 | `MODEL_CALL_END` | `input_tokens: 120, output_tokens: 8` |
| 18 | `REPLY_END` | `finished_reason: "completed"` |
| 19 | `done` | 只有 `session_id` |

续传验证：`last_event_id=15` 时第一帧是 `id: 16`，没有回到 1。

确认流程（含"写文件"那句）：`id: 20` `REPLY_START` → 21/22 模型调用开始结束 → 23 `REQUIRE_USER_CONFIRM`（`tool_calls` 里 `id: call_2`、`name: Write`、`input` 带绝对路径）→ 24 `confirm_required`，**到 24 就停住，没有 `done`**。

同意之后（新会话、先移走旧文件）：`id: 25` `TOOL_RESULT_START` → 26 `TOOL_RESULT_TEXT_DELTA` → 27 `TOOL_RESULT_END` `state: "success"` → 28 第二次 `MODEL_CALL_START` → 一连串 `TEXT_BLOCK_DELTA` → `REPLY_END` + `done`。沙箱里 `note.md` 变成 `36 字节 / 2026-12-29 17:41:05`。

## 6. 实际操作中的发现与问题总结

### 6.1 uv 建的环境没有 pip

第一条命令 `python -m pip install fastapi` 直接 `No module named pip`。不是环境坏了，是 uv 创建的 venv 默认不装 pip，`Scripts` 里只有 `python.exe`、`uvicorn.exe`。

正确做法是 `uv pip install --python "<venv 的 python.exe>" fastapi`。**不要**用 `python -m ensurepip` 去补——那会在 uv 管理的环境里塞第二个 pip，后面排查版本问题时更乱。

### 6.2 PowerShell 变量不跨窗口

`$SID` 在窗口 B 里赋值，窗口 C 里就是空的。每个 PowerShell 窗口是独立进程。症状是 URL 拼成 `/api/stream/`，服务端返回 `{"detail":"Not Found"}`。

### 6.3 变量插值会把查询串一起吃进去

```powershell
"$base/api/stream/$SID?last_event_id=0"     # 错
```

PowerShell 解析变量名时允许 `?`，于是它去找一个叫 `$SID?last_event_id` 的变量，取到空串，URL 变成 `/api/stream/=0`。这时服务端返回的是 `{"detail":"会话不存在"}`——**路由匹配上了，但那不是你的 id**。

两种 404 要分清：

* `{"detail":"Not Found"}`：路由没匹配（URL 拼错）
* `{"detail":"会话不存在"}`：路由匹配了，注册表里没这个 id（id 失效或串了字符）

对策：一律写成 `${SID}?last_event_id=0`。

### 6.4 会话只活在内存里，重启就没了

这一章里遇到过两次：一次是误按 `Ctrl+C` 把服务停了，一次是同一端口起了新进程。`GET /api/sessions` 返回空表就是最直接的判据，比猜快得多。

### 6.5 `Write` 的"读后写"守卫

```
Error: File C:\...\sandbox\note.md exists but has not been read yet.
You must read the file first before writing to it.
```

第 10 章这个 agent 只挂了 `Write()`，**没有 `Read`**。所以只要目标文件事先存在，就永远写不进去。`note.md` 是课程包里 12/15 就在的，所以第一次演示必然是这个报错。

解决：把旧文件改名移走，再新建会话重演。状态码三条一起看：`TOOL_RESULT_END.state` 不是 error、文件重新出现、`LastWriteTime` 是今天。

### 6.6 "文件存在"不等于"这次写进去了"

第一次看到 `note.md` 36 字节、内容正确，差点当成成功——但它的 `LastWriteTime` 是 `2026/12/15 13:36:31`。内容又和假模型要写的一字不差，肉眼分不出。

判据必须是因果：**把旧文件移走 → 走一遍确认 → 新文件出现且时间戳是当下**。移走的那份留着当对照（`note.old.md`），时间戳不动就是最好的证明。

### 6.7 同一会话里帧会重复一次（代码级缺陷）

抓 `after.txt` 时 `id: 29`、`id: 30` 各出现了两遍。原因在 `subscribe()`：

```python
self.subscribers.append(queue)      # 先把自己挂进订阅者
try:
    for frame in self.buffer:       # 再回头补历史
        if seq > from_seq: yield frame
    while True:
        frame = await queue.get()   # 然后才跟实时
```

第一行和第三行之间有个时间窗口：队列已经挂上了，历史还没补完。这期间新产生的帧会**同时**进队列和进缓冲，补历史发一次、队列再发一次。

规避办法：等这一轮跑完再拉流（`Start-Sleep 2` 之后订阅），就不会撞窗口。真要修，前端只要记住已收到的最大 seq、`seq <= 上次` 就丢掉。

### 6.8 `EventSource` 的自动重连会把整轮重放一遍

验证页用原生 `EventSource`，URL 里不带 `last_event_id`（`static/index.html` 第 45 行 `new EventSource('/api/stream/${sessionId}')`），收到 `TEXT_BLOCK_DELTA` 就 `log.textContent += delta`（第 59 行）。

`done` 之后后端关连接，`EventSource` 认为这是网络故障，自动重连原 URL；服务端从第 1 帧重放，前端再追加一次，页面上那段话就变成两份。

这和第 6.7 节那个重复**来源不同**：一个是浏览器重连，一个是服务端补历史与实时队列重叠。两个都记下来，第 11 章用"手写 fetch + 记最大 seq"一起解决。

## 7. 验收自检

| # | 检查项 | 结果 |
|---|---|---|
| 1 | 服务能起，8848 可访问 | ✓ |
| 2 | `/api/chat` 秒回 `ok: true` | ✓ |
| 3 | 一轮 19 帧，帧号连续 | ✓ |
| 4 | `last_event_id=15` 时从 16 开始 | ✓ |
| 5 | 同一会话连发两次，第二次 409 | ✓（第 12 章复验） |
| 6 | 含"写文件"的句子能触发 `REQUIRE_USER_CONFIRM` + `confirm_required` | ✓ |
| 7 | 同意后工具执行、文件落盘且时间戳为当下 | ✓ |
| 8 | 没有 `.env` 的 key 出现在任何输出里 | ✓ |

## 8. 学习心得

这一章真正的分界线只有一行 `asyncio.create_task`。想通这一点，前面九个脚本就变成了一个"能被浏览器催着干活"的服务；想不通，就会一直想在那个 `await` 后面等结果，然后被超时、白屏、并发这三件事轮流教育。

另一个收获是"证据链"这件事。`note.md` 第一次看起来是成功的——内容对、字节数对，只有时间戳不对。移走旧文件、重跑、看新时间戳，这条因果链才算闭合。做技术记录时，能被别人复现的那一步比"我看到它对"值钱得多。

## 9. 参考资料

* 课程页：<https://datawhalechina.github.io/mini-workbuddy/10-%E5%90%8E%E7%AB%AF%E6%8A%8A%E4%BA%8B%E4%BB%B6%E6%B5%81%E5%87%BA%E5%8E%BB.html>
* 官方仓库：<https://github.com/datawhalechina/mini-workbuddy>
* 课程代码：`code/ch10/`（`main.py` / `runtime.py` / `mock_model.py` / `static/index.html`）
* SSE 规范（`text/event-stream`、`id:` / `event:` / `data:` 三行一组）：<https://html.spec.whatwg.org/multipage/server-sent-events.html>
* `asyncio.wait` 与 `asyncio.wait_for` 的差异：<https://docs.python.org/3/library/asyncio-task.html#asyncio.wait>
