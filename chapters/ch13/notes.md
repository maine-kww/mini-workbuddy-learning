# 第 13 章学习笔记：日志、成本与可观测

## 1. 本章目标

前 12 章界面能看到"发生了什么"，但看不到"花了多少、花了多久、哪里失败"。本章补上这一层：

1. 把每次模型调用、每次工具执行落成一行 JSONL
2. 用两个只读接口暴露汇总和明细
3. 界面上给出一块"成本与用量"面板

## 2. 核心概念

### 2.1 只加一层，不动 Agent

`ch13/main.py` 复用 `ch12` 的 app，做三件事：

```python
class UsageSession(ch12.Session):
    def _emit(self, event_type, data):
        super()._emit(event_type, data)     # 原样吐给前端
        recorder.observe(event_type, data)  # 顺手记一笔

class UsageRegistry(ch12.Registry):
    def create(self, agent_factory):
        ...
```

关键点：**记账是"旁听"**，不改帧、不改 `_emit` 的返回值。所以第 10–12 章的所有行为一字未动，`try/except` 包一层 `[telemetry] 记账失败` 就能保证记账出错不影响主流程。

### 2.2 两个新接口

| 接口 | 返回 |
|---|---|
| `GET /api/usage?session_id=...` | `{"summary": {...}, "price": {"in": 2, "out": 8}}` |
| `GET /api/usage/log?session_id=...&limit=200` | `{"items": [逐条记录]}` |

挂载顺序有讲究：`app.router.routes = [r for r in ... if not isinstance(r, Mount)]` 先把静态目录摘下来，加完两条路由再 `mount("/")` 挂回去。不摘的话 `Mount("/")` 会兜住所有路径，`/api/usage` 永远匹配不到。

### 2.3 一行一条，`kind` 分两类

`logs/usage.jsonl` 每行一个 JSON：

```json
{"kind": "model_call", "session_id": "...", "model": "mock", "input_tokens": 180, "output_tokens": 4, "cached_tokens": 0, "elapsed_ms": 426, "cost": 0.000392, "ts": ...}
{"kind": "tool", "session_id": "...", "tool": "Write", "state": "success", "elapsed_ms": 53, "ts": ...}
```

为什么选 JSONL 而不是一个大 JSON：追加写不用读全文、不会因为进程崩在写一半而整份坏掉、`tail -f` 能直接看。

### 2.4 成本要"算得出来"

```python
def cost_of(input_tokens, output_tokens):
    return input_tokens / 1_000_000 * PRICE_IN + output_tokens / 1_000_000 * PRICE_OUT
```

默认 `PRICE_IN=2`、`PRICE_OUT=8`（元/百万 token），启动时打印一行提醒。实测 540 输入 + 31 输出：

\[
540 \times \frac{2}{10^6} + 31 \times \frac{8}{10^6} = 0.00108 + 0.000248 = 0.001328
\]

和接口返回的 `cost: 0.001328` 对得上。这一条是"账能对上"的判据：单价换了、算错了，总额立刻失真。

### 2.5 汇总里的三个"慢与坏"

`summary()` 除了计数和 token，还给三个诊断字段：

* `elapsed_ms`：所有模型调用耗时之和（不含工具）
* `slowest`：最慢的那一条模型调用（整条记录，不是数字）
* `failed_tools`：`kind=tool` 且 `state != success` 的清单

有这三样，"为什么这一轮慢"和"哪个工具在拖"就不用猜了。

### 2.6 缓存 token 单独算

`cached_tokens` 单列，不计价。这是云厂商的实际计费方式：命中缓存的输入 token 便宜一个数量级。本章 `mock` 恒为 0，接真模型时这一列才有意义。

## 3. 实操环境

* 系统：Windows，PowerShell 7
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch13`
* 服务：`main.py`，端口 8023（避开 8000/8012/8013），`MOCK=1`
* 账本：`code\ch13\logs\usage.jsonl`
* 本章文件：`main.py` / `telemetry.py` / `app.js`（在 ch11 基础上加"成本与用量"面板）/ `index.html` / `style.css`

## 4. 实操步骤

### 4.1 起服务

```powershell
$env:MOCK = '1'
$env:PORT = '8023'
& 'C:\Users\<your-username>\.venv\Scripts\python.exe' 'C:\Users\<your-username>\mini-workbuddy\code\ch13\main.py'
```

启动会打印两行 `[telemetry]`，其中一行是账本路径，一行是价格。

### 4.2 跑一轮"带工具"的会话

浏览器开 `http://127.0.0.1:8023/`，发一句要写文件的话 → 允许一次 → 让这一轮完整走完。

### 4.3 看两个接口

```powershell
Invoke-RestMethod 'http://127.0.0.1:8023/api/usage?session_id=<id>' | ConvertTo-Json -Depth 6
Invoke-RestMethod 'http://127.0.0.1:8023/api/usage/log?session_id=<id>' | ConvertTo-Json -Depth 6
```

### 4.4 看账本文件

```powershell
Get-Content 'C:\Users\<your-username>\mini-workbuddy\code\ch13\logs\usage.jsonl' -Encoding UTF8
```

## 5. 运行结果总结

会话 `be36b7805c63`，汇总：

```
model_calls   3
tool_calls    1
input_tokens  540
output_tokens 31
cached_tokens 0
cost          0.001328
elapsed_ms    761
slowest.elapsed_ms 426
failed_tools  []
```

明细 4 行：

| # | kind | 内容 | 耗时 | 成本 |
|---|---|---|---|---|
| 1 | model_call | 180 / 4 | 426ms | ¥0.000392 |
| 2 | tool | `Write` success | 53ms | — |
| 3 | model_call | 180 / 24 | 3ms | ¥0.000552 |
| 4 | model_call | 180 / 3 | 332ms | ¥0.000384 |

账本 `usage.jsonl` 709 字节。

界面面板：3 次模型调用、1 次工具调用、540 / 31 tok、缓存 0、¥0.0013，下方时间线 `✓ Write 53ms`。

## 6. 实际操作中的发现与问题总结

### 6.1 `Start-Process -RedirectStandardOutput` 起不来

```
Start-Process -FilePath python.exe -ArgumentList main.py -RedirectStandardOutput ch13.log
```

进程挂住、`ch13.log` 0 字节、端口没监听。PID 29312 / 33520 两个都卡着。

改用后台任务 + **绝对路径**：

```powershell
$env:MOCK='1'; $env:PORT='8023'
& 'C:\Users\<your-username>\.venv\Scripts\python.exe' 'C:\...\ch13\main.py' 2>&1
```

注意 `.\main.py` 会找不到文件——工作目录不在 `ch13`，必须绝对路径。

### 6.2 "第二次模型调用只要 3ms"

`slowest.elapsed_ms = 426`、第二条却只有 3ms。这不是计量错，是 `mock` 本来就不耗时；那 3ms 是调度开销。真正要看的指标是 `elapsed_ms` 合计和 `slowest`，单条 3ms 说明不了什么。

### 6.3 记账失败不该让对话失败

`observe()` 外面套 `try/except`，失败只打印 `[telemetry] 记账失败`。这条设计在磁盘满、文件被占用时救场——用户宁可丢一行账，也不愿整轮对话崩掉。

### 6.4 `tool_calls` 只有 1 但界面卡片有 2 个

一次 `Write` 会走 `TOOL_RESULT_START` / `TEXT_DELTA` / `END` 三帧，界面上可能渲染成一个卡片带一段返回文字。计数只按 `kind=tool` 的**记录条数**算，所以是 1。看数字时要先确认口径：这个 1 是"一次工具执行"，不是"一个卡片"。

## 7. 验收自检

| # | 检查项 | 结果 |
|---|---|---|
| 1 | 8023 起得来，启动打印账本路径与价格 | ✓ |
| 2 | `/api/usage` 返回 summary + price | ✓ |
| 3 | `/api/usage/log` 返回逐条明细 | ✓ |
| 4 | 账本 4 行、709 字节，JSONL 可逐行解析 | ✓ |
| 5 | 成本 0.001328 与手算一致 | ✓ |
| 6 | `failed_tools` 为空（本轮无失败） | ✓ |
| 7 | 界面面板数字与接口一致 | ✓ |
| 8 | 账本内无 key、无密码 | ✓ |

## 8. 学习心得

这一章最值得记的不是面板，是"旁听式"这三个字。`_emit` 里多一行 `recorder.observe(...)`，前 12 章的行为一点没变——这比"在 Agent 内部各处埋点"稳得多，因为埋点会把业务逻辑和统计逻辑缠在一起，改一处统计就要动一次主流程。

另一个是"账要能对上"。接口说 ¥0.001328，手算也是 ¥0.001328，这才叫核对；只看"有数字"等于没核。`slowest` 和 `failed_tools` 也同理：它们是给"为什么慢/为什么坏"准备的答案，不是给仪表盘好看用的。

## 9. 参考资料

* 课程页：<https://datawhalechina.github.io/mini-workbuddy/13-%E6%97%A5%E5%BF%97%E6%88%90%E6%9C%AC%E4%B8%8E%E5%8F%AF%E8%A7%82%E6%B5%8B.html>
* 官方仓库：<https://github.com/datawhalechina/mini-workbuddy>
* 课程代码：`code/ch13/`（`main.py` / `telemetry.py` / `app.js`）
* JSON Lines 格式：<https://jsonlines.org/>
* FastAPI 路由与 `Mount` 的匹配顺序：<https://fastapi.tiangolo.com/advanced/sub-applications/>
