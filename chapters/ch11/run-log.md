# 第 11 章运行记录

> 时间：2026-12-29 17:55 起
> 机器：Windows / PowerShell 7 + Edge；`MOCK=1`；端口 8000
> 目录：`C:\Users\<your-username>\mini-workbuddy\code\ch11`

## 1. 起服务

```
PS C:\...\ch11> $env:MOCK = "1"
PS C:\...\ch11> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
INFO:     Started server process [26824]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

与第 10 章并存：8848（ch10）与 8000（ch11）同时在跑。

## 2. 端口自查

```
PS C:\...\ch11> & C:\Windows\System32\curl.exe -s http://127.0.0.1:8000/ | Select-String -Pattern '<title>'
<title>mini-workbuddy</title>
```

第一次自查之前，浏览器里刷出来的是 `<title>第 10 章 · SSE 最小验证页</title>`（8848 的旧标签页），换端口才对。

## 3. 一次问答

输入"你好"，右栏「用量」：

```
模型调用        1
工具调用        0
输入 tokens     120
输出 tokens     8
本轮耗时        0.8s
```

右栏「注入与事件」倒序首屏：

```
done
REPLY_END
MODEL_CALL_END          180/4 tok      ← 这里显示的是当时那一轮的实测值
TEXT_BLOCK_END
TEXT_BLOCK_END
TEXT_BLOCK_END
TEXT_BLOCK_DELTA
...
```

中间区只有一份回复文字。对比第 10 章验证页（同一句话显示两份），本章的 `lastEventId` + `fetch` 组合把重放挡掉了。

![第11章 三栏界面一次问答，回复只有一份](screenshots/01-ch11-ui-first-reply.png)

## 4. mock 场景

```
http://127.0.0.1:8000/mock.html?scene=tool
http://127.0.0.1:8000/mock.html?scene=task
```

* tool：工具卡片（调用名 / 参数 / 返回正文），右栏工具调用计数 1
* task：任务清单，逐步勾选

`mock.html` 里 `window.WB_MOCK = true`，`app.js` 顶部 `const MOCK = Boolean(window.WB_MOCK)` 为真时 `connect()` 直接 return，不连后端。

![第11章 mock 工具场景](screenshots/02-ch11-mock-tool.png)

![第11章 mock 任务清单场景](screenshots/03-ch11-mock-task.png)

## 5. 确认悬挂态

触发 `Write` 的一句之后：

* 中间 `tool` 卡片下方：`需要确认：Write（第 12 章接上按钮）`
* 底部：`等你确认`
* `btn-send.disabled = true`

没有任何按钮能把流程推下去——本章到此为止。

![第11章 悬挂确认：需要确认 Write，发送键变灰](screenshots/04-ch11-waiting-confirm.png)

## 6. 回放尝试（失败）

```
http://127.0.0.1:8000/?session=7af6f2995c99
```

打开后右栏显示的是一个新 id、0 条消息。

原因：本章 `init()` 无条件 `POST /api/sessions`，不读 `location.search`。第 12 章之后才有 `?session=` 回放。

## 7. 异常与处置

| # | 现象 | 定位 | 处置 |
|---|---|---|---|
| 1 | 界面是"第 10 章验证页" | 标签页仍停在 8848 | 改到 8000，用标题自查 |
| 2 | 想回放历史会话打不开 | 本章不支持 `?session=` | 证据当场截 |
| 3 | 日志里多个 `TEXT_BLOCK_END` | 假模型每片新建 `ChatResponse` | 不改，属第 12 章同源现象 |

## 8. 结果分析

* **mount 复用**：`import main as ch10` + 摘掉 `/` 路由 + 挂静态目录，五个接口零改动。这是"分层"最直接的一次收益。
* **SSE 客户端 40 行**：`fetch` + `getReader` + `\n\n` 分帧 + `lastEventId`，把 `EventSource` 的三个坑一次性绕开。
* **两套渲染共用一套 reducer**：真后端与 `mock.html` 走同一个 `handle()`，所以 mock 场景的界面可信度足够高。
* **缺口是设计**：确认按钮留到第 12 章，本章只显示状态。
