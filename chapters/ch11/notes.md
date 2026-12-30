# 第 11 章学习笔记：前端把事件拼成界面

## 1. 本章目标

后端第 10 章已经把帧吐出来了，本章只做一件事：**把这些帧拼成一个能用的界面**。

目标三条：

1. 后端一行不改，靠挂静态目录把三栏界面挂到同一个进程上
2. 用 40 行的 SSE 客户端替掉 `EventSource`，解决重连重放
3. 界面上看到的东西全部由帧驱动：气泡、工具卡、右栏用量、事件日志

## 2. 核心概念

### 2.1 复用 ch10，只加一个 `mount`

```python
sys.path.insert(0, str(CH10))
import main as ch10
app = ch10.app
app.router.routes = [r for r in app.router.routes if getattr(r, "path", "") != "/"]
app.mount("/", StaticFiles(directory=str(HERE), html=True))
```

要点：

* 直接 `import main as ch10` 复用整个 app，五个接口一个都不用重写
* 必须先把 ch10 自带的 `/` 路由摘掉，否则 `Mount` 挂不上去（同路径冲突）
* `StaticFiles(..., html=True)` 让 `/` 自动返回 `index.html`
* 过滤路由用 `getattr(r, "path", "")`，因为 `Mount` 没有 `path` 但有 `path_format`

端口默认 **8000**，不是上一章的 8848——本章是独立服务，靠 `PORT` 环境变量改。

### 2.2 为什么不要 `EventSource`

`EventSource` 有三个坑：

1. 连接一断就自动重连，而且**不带 `last_event_id`**，服务端从头重放（第 10 章实测文字两份）
2. 后端用 `done` 主动收尾，`EventSource` 把"正常关闭"也当成断线，立刻重连，形成死循环
3. 只能 GET，不能带自定义头，也没法 `AbortController` 取消

所以本章手写 `fetch` + `ReadableStream`：

```js
const res = await fetch(url, { signal, headers: { Accept: "text/event-stream" } });
const reader = res.body.getReader();
const decoder = new TextDecoder("utf-8");
let buf = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buf += decoder.decode(value, { stream: true });
  let idx;
  while ((idx = buf.indexOf("\n\n")) !== -1) {           // 按空行分帧
    const raw = buf.slice(0, idx);
    buf = buf.slice(idx + 2);
    const frame = parseFrame(raw);
    if (frame) onFrame(frame);
  }
}
```

`TextDecoder(..., { stream: true })` 是必须的：一个 UTF-8 汉字可能被拆在两个 `read()` 之间，不加 `stream: true` 会出现半个字的乱码。

### 2.3 一个变量解决重复：`lastEventId`

```js
onFrame: (frame) => {
  if (frame.id) state.lastEventId = frame.id;
  handle(frame.event, frame.data);
}
```

重连时 URL 带 `?last_event_id=${state.lastEventId}`，服务端只补之后没收到过的帧。第 10 章那两个重复问题（`subscribe` 重叠窗口、`EventSource` 重放）在这一行之下都不再表现为"文字两份"：小于等于已收最大 id 的帧不会被发回来。

配套还有两条：

* `state.connecting` 去重——连点两次发送不会开两条流抢同一批帧
* **收到 `done` 不要 `break`**：`done` 之后由服务端关连接，`read()` 自然返回 `{done: true}`。手动 break 会在回放历史时碰到第一个 `done` 就停，后面几轮的帧永远渲染不出来

### 2.4 三种块，一套 reducer

`handle(type, d)` 是一个纯 reducer，按事件类型改三份状态：

| 状态 | 来自哪些帧 | 显示在哪 |
|---|---|---|
| `state.messages` | `REPLY_START` / `TEXT_BLOCK_*` / `TOOL_*` | 中间对话区 |
| `state.stats` | `MODEL_CALL_START/END` | 右栏"用量" |
| `state.log` | 所有帧 | 右栏"注入与事件"（倒序） |

`REPLY_START` 时 `stats.startAt = performance.now()`，`MODEL_CALL_END` 时累加 `inTok / outTok`，右栏的"本轮耗时"用 `performance.now() - startAt` 现算——所以它一直在涨，不是死数字。

### 2.5 第 11 章刻意留下的缺口

收到 `confirm_required`：

```js
setStatus("等你确认");
notice.textContent = `需要确认：${names}（第 12 章接上按钮）`;
```

发送键 `disabled = true`，界面上不去、也点不了确认。这不是 bug，是章节边界：本章只负责"把状态显示出来"，按钮和 `/api/confirm` 的对接在第 12 章。

### 2.6 `mock.html` 五个场景

`mock.html` 里 `window.WB_MOCK = true`，走 `mock_data.js` 造帧，不连后端：

| 场景 | 看什么 |
|---|---|
| `?scene=empty` | 空态 |
| `?scene=stream` | 流式输出中 |
| `?scene=tool` | 工具执行中（卡片有名字、参数、返回） |
| `?scene=error` | 出错态 |
| `?scene=task` | 任务清单 |

它的作用是**把渲染和网络拆开**：界面长得不对，先在 mock 里改，不用等后端。

## 3. 实操环境

* 系统：Windows，PowerShell 7，浏览器 Edge
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch11`
* 服务：`C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py`，默认端口 8000，`MOCK=1`
* 依赖：沿用第 10 章的 fastapi / uvicorn，无需新装
* 本章文件：`main.py`(1327B) / `index.html`(2916B) / `app.js`(20974B) / `style.css`(8218B) / `mock_data.js`(10791B) / `mock.html`(2835B)

## 4. 实操步骤

### 4.1 起服务

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch11'
$env:MOCK = "1"
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

看到 `Uvicorn running on http://127.0.0.1:8000`。

### 4.2 先确认端口上是谁

```powershell
& C:\Windows\System32\curl.exe -s http://127.0.0.1:8000/ | Select-String -Pattern '<title>'
```

返回 `<title>mini-workbuddy</title>` 才是本章界面；如果看到"第 10 章 · SSE 最小验证页"，那是 8848 的旧标签页。

### 4.3 发一句话

浏览器打开 `http://127.0.0.1:8000/`，等右栏连接状态变"已连接"，输入"你好"，回车。

### 4.4 看两个 mock 场景

同一服务，直接开：

* `http://127.0.0.1:8000/mock.html?scene=tool`
* `http://127.0.0.1:8000/mock.html?scene=task`

## 5. 运行结果总结

### 5.1 真后端一次问答

| 位置 | 观察到的 |
|---|---|
| 中间 | 一问一答，回复文字**只有一份**（第 10 章验证页那种重复没有了） |
| 右栏用量 | 模型调用 1、工具调用 0、输入 120 tok、输出 8 tok、本轮耗时 0.8s |
| 右栏事件日志 | 从 `done` 往下倒序：`REPLY_END` / `MODEL_CALL_END` / `TEXT_BLOCK_END` … / `REPLY_START` |

### 5.2 mock 场景

* `?scene=tool`：工具卡片显示调用名、参数、返回正文，右栏"工具调用"计数 +1
* `?scene=task`：任务清单按步骤显示勾选状态

### 5.3 撞上确认时的界面状态

发一句能触发 `Write` 的话，界面出现：

* 中间：`tool` 卡片 + 一行 `需要确认：Write（第 12 章接上按钮）`
* 底部状态：`等你确认`
* 发送键变灰，输入框还能打字但发不出去

## 6. 实际操作中的发现与问题总结

### 6.1 打开的可能是上一个端口

第一次截图截的是 8848 的"SSE 最小验证页"，因为浏览器标签页还停在第 10 章。判断方法只有一条：**看标题和网址端口**。8000 才是三栏界面。

`curl -s .../ | Select-String '<title>'` 是最快的自查，比翻标签页可靠。

### 6.2 `/?session=` 回放这一章不生效

第 12、13 章可以用 `?session=<id>` 直接回放某一轮，第 11 章**不行**：打开就是一个新会话，历史不在。

原因是第 11 章的 `init()` 一进来就 `POST /api/sessions` 新建，不读 URL 参数。所以本章的证据必须当场截，事后补不出来。

### 6.3 `done` 之后不要手动断

一开始想"收到 `done` 就 `break`"，结果回放时只渲染第一轮——缓冲区里每轮都有一个 `done`，碰到第一个就停了。正确做法是让服务端关连接，`read()` 自己返回结束。代码里那两行注释就是踩过之后补的。

### 6.4 文字只出现一份的原因要看两层

界面上"不重复"不是因为后端修了，而是前端两层兜住：

* `lastEventId` 让重连只补增量（挡掉 `EventSource` 式整轮重放）
* `fetch` 不会自动重连（挡掉"正常关闭被当断线"的死循环）

第 10 章那两个代码级缺陷依然在 `runtime.py` 里，只是从界面上看不见了。这一点要在笔记里说清楚，不然下章改后端时会以为已经修好。

### 6.5 悬挂确认时发送键为什么要变灰

`confirm_required` 之后这一轮还没结束，后端 `/api/chat` 会返回 409（`上一条回复还在进行中`）。界面先把发送键禁掉，用户就不会点了没反应还不知道为什么。

## 7. 验收自检

| # | 检查项 | 结果 |
|---|---|---|
| 1 | 8000 返回 `mini-workbuddy` 三栏界面 | ✓ |
| 2 | 后端代码未改动即可用（只加 mount） | ✓ |
| 3 | 一轮问答文字只有一份 | ✓ |
| 4 | 右栏用量：1 次调用 / 120 / 8 / 0.8s | ✓ |
| 5 | 事件日志倒序、每帧一条 | ✓ |
| 6 | `?scene=tool` 与 `?scene=task` 都能渲染 | ✓ |
| 7 | 撞确认时 `等你确认` + 发送键变灰 | ✓ |
| 8 | 无 key、无密码出现在页面或控制台 | ✓ |

## 8. 学习心得

这一章最重要的一行不是渲染，是 `if (frame.id) state.lastEventId = frame.id`。 SSE 本质是"带序号的广播"，只要客户端记住最大序号，所有重复、断线、重放问题都退化成一次参数传递。反过来，用 `EventSource` 就得跟它的自动重连机制对抗，越对抗越乱。

第二个感受是"章节边界"这件事。第 11 章明明看到"需要确认"了，却故意不给按钮——这不是偷懒，是把"显示状态"和"改变状态"切开。做到第 12 章时，前半段的基础设施一行都不用重写，只需要把 `confirm` 接上。

## 9. 参考资料

* 课程页：<https://datawhalechina.github.io/mini-workbuddy/11-%E5%89%8D%E7%AB%AF%E6%8A%8A%E4%BA%8B%E4%BB%B6%E6%8B%BC%E6%88%90%E7%95%8C%E9%9D%A2.html>
* 官方仓库：<https://github.com/datawhalechina/mini-workbuddy>
* 课程代码：`code/ch11/`（`main.py` / `index.html` / `app.js` / `style.css` / `mock_data.js` / `mock.html`）
* `ReadableStream.getReader()`：<https://developer.mozilla.org/zh-CN/docs/Web/API/ReadableStream/getReader>
* `TextDecoder` 的 `stream` 选项：<https://developer.mozilla.org/zh-CN/docs/Web/API/TextDecoder>
* `EventSource` 自动重连行为：<https://developer.mozilla.org/zh-CN/docs/Web/API/Server-sent_events/Using_server-sent_events>
