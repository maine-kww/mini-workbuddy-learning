# 第 11 章实操回执与批改记录

> 记录日期：2026-12-29
> 环境：Windows + PowerShell 7 + Edge；`MOCK=1`；端口 8000（不是 8848）

## 一、操作任务单

### 任务 1：起服务，并且确认端口上确实是本章界面

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch11'
$env:MOCK = "1"
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

另一个窗口自查：

```powershell
& C:\Windows\System32\curl.exe -s http://127.0.0.1:8000/ | Select-String -Pattern '<title>'
```

成功判据：`Uvicorn running on http://127.0.0.1:8000`；`curl` 返回 `<title>mini-workbuddy</title>`。

### 任务 2：发一句话，看三栏

浏览器打开 `http://127.0.0.1:8000/` → 右栏连接状态变"已连接" → 输入"你好"回车。

成功判据：

* 中间出现一问一答，回复文字**只有一份**
* 右栏用量：模型调用 1、输入 120 tok、输出 8 tok
* 右栏事件日志倒序，第一条是 `done`

### 任务 3：看两个 mock 场景

打开 `http://127.0.0.1:8000/mock.html?scene=tool` 与 `?scene=task`。

成功判据：tool 场景有工具卡片和返回正文；task 场景有任务清单与勾选状态。

## 二、实际执行回执

### 回执 1：服务起来了（截图 01）

```
INFO:     Started server process [26824]
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

批注：这里刻意不设 `PORT`，用默认 8000。第 10 章的 8848 还开着，两个服务同机并行没问题。

### 回执 2：第一次打开的是旧页面（走了一次弯路）

页面标题是"第 10 章 · SSE 最小验证页"，地址栏 8848。

批注：浏览器标签页停在第 10 章的验证页上，直接刷新就以为打开了新界面。判据只有标题和端口两条，所以补了 `curl -s ... | Select-String '<title>'`。改成 8000 之后：

```
PS C:\...\ch11> & C:\Windows\System32\curl.exe -s http://127.0.0.1:8000/ | Select-String -Pattern '<title>'
<title>mini-workbuddy</title>
```

### 回执 3：一次问答，文字一份（截图 01）

中间区：

```
你：你好
Buddy：你好！我是 mini-workbuddy，一个本地智能体工作台……
```

右栏「用量」：

```
模型调用        1
工具调用        0
输入 tokens     120
输出 tokens     8
本轮耗时        0.8s
```

右栏「注入与事件」（倒序）：

```
17:58:41  done
17:58:41  REPLY_END
17:58:41  MODEL_CALL_END        120/8 tok
17:58:41  TEXT_BLOCK_END
17:58:41  TEXT_BLOCK_END
17:58:41  TEXT_BLOCK_END
17:58:41  TEXT_BLOCK_DELTA
...
```

批注：三条现象一次对上——文字不重复（`lastEventId` 生效）、用量与后端 `MODEL_CALL_END` 的 120/8 一致、事件日志是倒序且每帧一条。日志里连续几个 `TEXT_BLOCK_END` 是假模型每片 `yield` 一个新 `ChatResponse` 造成的（第 12 章会再遇到），不是渲染错。

### 回执 4：`mock.html?scene=tool`（截图 02）

界面显示工具卡片：调用名、参数、返回正文都齐，右栏"工具调用"计数为 1。

批注：这个场景不连后端，全部由 `mock_data.js` 造帧。它的价值是把"渲染是否正确"和"网络是否正常"分开验证——真后端出问题时，先来这里看一遍就知道是不是前端的事。

### 回执 5：`mock.html?scene=task`（截图 03）

任务清单按步骤列出，已完成项带勾选。

### 回执 6：撞上确认时的界面（截图 04）

中间：`tool` 卡片 + 一行

```
需要确认：Write（第 12 章接上按钮）
```

底部状态：`等你确认`；发送键变灰不可点。

批注：这是本章的"故意缺口"。后端 `/api/confirm` 已经在跑了，前端没接。下一章就是把这一行换成按钮。

### 回执 7：`/?session=` 回放无效

想补一张本章的历史截图，打开 `http://127.0.0.1:8000/?session=<已有 id>`，结果是一个空的新会话，右栏显示新 id。

批注：第 11 章的 `init()` 无条件 `POST /api/sessions` 新建，不解析 URL 参数；第 12、13 章才有回放。所以本章的界面证据只能当场截，事后补不出来——这条记下来，免得下次又白折腾。

## 三、批改结论

| 任务 | 结论 | 说明 |
|---|---|---|
| 1 起服务 | 通过 | 端口 8000，标题自查通过 |
| 2 三栏问答 | 通过 | 文字一份 / 用量 1 次 120-8 / 日志倒序 |
| 3 mock 场景 | 通过 | tool 与 task 均正确渲染 |

需要记住的两条：

1. **端口换代**：第 10 章 8848、第 11 章 8000、第 12 章又回 8000（要手动改 `PORT` 避开）。判断"打开的是哪个"永远只看端口 + 标题。
2. **本章不能回放**：截图必须当场拍，不能像 12/13 章那样用 `?session=` 补。
