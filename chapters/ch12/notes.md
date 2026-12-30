# 第 12 章学习笔记：交互闭环

## 1. 本章目标

第 11 章界面能看到"需要确认"，但按不下去。本章把那个缺口补上，让三条交互真正跑通：

1. **权限确认**：工具调用前停下来问，用户选"允许一次 / 一直允许 / 拒绝"
2. **提问**：模型借同一套通道问用户一句话，把答案带回去当参数
3. **中断**：回复还在跑的时候，用户能喊停

三条都要求同一件事：**把暂停中的回复从挂起到唤醒接起来**。

## 2. 核心概念

### 2.1 三种交互，一条通道

| 交互 | 触发 | 走哪条路 |
|---|---|---|
| 权限确认 | 工具调用命中"需要问"的规则 | `REQUIRE_USER_CONFIRM` → 用户 `decision` → `ConfirmResult` |
| 提问 | 模型主动调 `ask_user` | 同上，答案放在 `input` 里覆盖参数 |
| 中断 | 用户点停止 | `/api/interrupt` → `UserInterruptEvent` 或 `task.cancel()` |

确认和提问共用 `/api/confirm`，区别只有一个字段：`input`。提问时把答案塞进 `input`，`args.update(body.input)` 一覆盖，`ask_user` 就收到了用户的原话。

### 2.2 挂起靠一个字段，唤醒靠 `start_resume`

```python
pending = session.confirm_pending
if pending is None:
    raise HTTPException(409, "当前没有待确认的调用")
...
session.confirm_pending = None
await session.start_resume(UserConfirmResultEvent(reply_id=pending.reply_id, confirm_results=[result]))
```

要点：

* `confirm_pending` 只存**当前这一批**待确认调用；非空时这一轮就没结束（第 10 章 `finally` 里那条分支）
* 唤醒不是"接着跑原来那个 task"，而是 `start_resume` 起了一段新的恢复流程，`reply_id` 传回去把上下文接上
* 所以确认之后 `REPLY_END`／`done` 会晚一拍才到，因为它是新任务发的

### 2.3 三种 `decision` 的差别

| decision | `confirmed` | 副作用 |
|---|---|---|
| `allow` | True | 只这一次放行 |
| `always` | True | 额外带一条 `PermissionRule(tool_name, rule_content="", ALLOW)`，后面同类调用不再问 |
| `deny` | False | 工具不执行，返回 `is denied` |

有两个细节值得记：

1. `rule_content=""` 是"匹配这个工具的所有调用"，不是"匹配空参数"
2. 代码里**不自己写** `permission_context`，只把规则塞进 `ConfirmResult.rules`。因为框架处理回执时会逐条 `add_rule`，两边都写会重复入库

### 2.4 框架里的 `input` 是字符串

```python
args = json.loads(target.input) if isinstance(target.input, str) else dict(target.input or {})
...
input=json.dumps(args, ensure_ascii=False)
```

`ToolCallBlock.input` 在框架里是 **JSON 字符串**，不是 dict。所以要先 `json.loads`、改完再 `json.dumps` 回去。直接当 dict 用会在 `args.update` 处炸掉。

### 2.5 中断的两条路，别用错

```python
async def interrupt(self) -> str:
    if self.confirm_pending is not None:
        pending, self.confirm_pending = self.confirm_pending, None
        await self.start_resume(UserInterruptEvent(reply_id=pending.reply_id))
        return "已放弃本次确认"
    if self.task and not self.task.done():
        self.task.cancel()
        return "已取消本次回复"
    return "当前没有进行中的任务"
```

顺序不能换：

* **先看有没有挂着确认**。这时候任务本身在等一个永远不会来的答复，`cancel()` 也能停，但框架收不到"用户放弃了"，状态会脏
* 没有挂起才 `cancel()` 正在跑的任务
* 都没有就返回"没有进行中的任务"

所以"点停止"到底停的是哪一个，取决于当时的状态，不是随便挑一条。

### 2.6 假模型的两个怪现象，不是界面错

`fake_model.py` 是手写的，有两处和真模型不一样：

1. **不发 `TOOL_CALL_START` / `TOOL_CALL_DELTA` / `TOOL_CALL_END`**，一次性返回整个 `ToolCallBlock`。前端靠这几个帧拿 `tool_call_name` 和累加"工具调用"计数，于是卡片名回落成 `tool`、右栏"工具调用"是 0
2. **每 8 字 `yield` 一个新的 `ChatResponse` 对象**，框架给每片都开一个新块，于是正文每 8 字断一行、`TEXT_BLOCK_START/END` 各出现 8 次

这两条都是"假模型的形状"问题，换成真模型（含 key 且不带 `MOCK`）就正常。记下来是为了别把时间花在调前端上。

### 2.7 三个触发词

| 输入包含 | 动作 | 只触发一次 |
|---|---|---|
| `写文件` | `Write` 到 `ch12\sandbox\notes.md` | `self.did_write` |
| `选` 或 `哪个` | `ask_user`，问题固定"这三张截图先拍哪一张？"，选项 `["确认弹窗","选择题弹窗","中断后的界面"]` | `self.did_ask` |

"只触发一次"很重要：同一会话里第二次说"写文件"不会再弹确认，不然连测三轮会一直卡在同一个地方。

## 3. 实操环境

* 系统：Windows，PowerShell 7，Edge
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch12`
* 服务：`main.py`（复用 `server.py`），**默认端口 8000**，与第 11 章冲突，本章改用 `PORT=8012`；中断演示另起 `8013` 并加 `MOCK_DELAY=0.25`
* 沙箱：`code\ch12\sandbox\`，`Write` 的目标是其中的 `notes.md`
* 本章文件：`server.py` / `runtime.py` / `fake_model.py` / `ask_user.py` / `app.js` / `index.html` / `style.css`

## 4. 实操步骤

### 4.1 换端口起服务

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch12'
$env:MOCK = "1"
$env:PORT = "8012"
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

中断演示另开一个：

```powershell
$env:MOCK = "1"
$env:MOCK_DELAY = "0.25"
$env:PORT = "8013"
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

### 4.2 允许一次

打开 `http://127.0.0.1:8012/`，发"帮我写文件，建个 notes.md"，弹确认框 → 点"允许一次"。

### 4.3 拒绝

新会话发同一句 → 点"拒绝"。

### 4.4 提问

新会话发"这三张截图选哪个先拍？" → 弹"需要你回答"的选择题 → 点"确认弹窗"。

### 4.5 中断（回复还在跑）

在 8013（慢速实例）上发一句长一点的，趁它还在吐字点停止。

### 4.6 中断（确认挂起时）

在挂起确认框的时候点停止（或用 `/api/interrupt`）。

## 5. 运行结果总结

### 5.1 允许一次

```
TOOL_RESULT_START     call_2 / Write
TOOL_RESULT_END       state: "success"
REPLY_END             finished_reason: "completed"
done
```

沙箱：

```
-a---  2026/12/30 8:28:41     41 notes.md
```

内容：`# 待办 / - 补第 12 章 / - 截三张图`。

### 5.2 拒绝

```
TOOL_RESULT_TEXT_DELTA   "tool \"Write\" is denied"
TOOL_RESULT_END          state: "denied"
REPLY_END                finished_reason: "completed"
done
```

没有 `error` 帧，文件没有变化。**拒绝是正常结束，不是报错**——这条区分很关键。

### 5.3 提问

```
TOOL_RESULT_TEXT_DELTA   "用户对「这三张截图先拍哪一张？」的回答：确认弹窗"
TOOL_RESULT_END          state: "success"   tool_call_id: "ask_1"
```

### 5.4 中断（回复进行中）

```
REPLY_END   finished_reason: "interrupted"
done
```

没有 `error` 帧，流正常收尾。

### 5.5 中断（确认挂起时）

`/api/interrupt` 返回：

```json
{"ok": true, "note": "已放弃本次确认"}
```

随后：

```
TOOL_RESULT_END   state: "interrupted"
REPLY_END         finished_reason: "interrupted"
```

## 6. 实际操作中的发现与问题总结

### 6.1 端口又是 8000

第 12 章和上一章默认端口一样。直接起会 `Errno 10048` 或者悄悄连到第 11 章的界面上去。`$env:PORT = "8012"` 是必须的，不是可选。

后来起 8013 时也报了 `[Errno 10048]`——说明之前已经有一个 8013 在跑。旧的实例继续可用，不要以为"起失败就没服务"。

### 6.2 `Errno 10048` 不等于服务死了

```
ERROR: [Errno 10048] error while attempting to bind on address ('127.0.0.1', 8013):
通常每个套接字地址(协议/网络地址/端口)只允许使用一次。
INFO: Waiting for application shutdown.
```

这是"新进程绑不上"，不代表老进程没了。先 `Get-NetTCPConnection -LocalPort 8013` 看谁占着，再决定杀掉还是直接用。

### 6.3 中断要选对实例

`MOCK_DELAY=0.25` 那个 8013 是专门为"来得及点停止"准备的。默认 0.05 时一轮 1 秒就跑完了，手速跟不上，点下去往往已经是 `finished_reason: completed`。

### 6.4 卡片名是 `tool`、"工具调用"为 0（假模型特性）

第一次看到很像是前端 bug：确认卡片标题写着 `tool`，右栏工具调用 0。对着 `app.js` 看，`TOOL_CALL_START` 里才 `block.name = d.tool_call_name`、`stats.tools += 1`。假模型不发这几个帧，所以名字和计数都没有来源。

记住判据：**如果是假模型，先怀疑帧的形状，不要改前端**。

### 6.5 正文每 8 字断行

同一现象的另一面。每片 `yield` 一个新 `ChatResponse`，框架给每片开一个 `TEXT_BLOCK`，`TEXT_BLOCK_START/END` 各 8 次。换成真模型就恢复成整段。

### 6.6 拒绝路径最容易误判成失败

`state: "denied"` 加上 `tool "Write" is denied` 那段文字，第一眼像报错。但它走的是正常 `done`，区别是 `TOOL_RESULT_END.state` 的取值：`success` / `denied` / `error` / `interrupted` 四个，只有 `error` 是真出错。

### 6.7 `notes.md` 已经存在，第二次写入不会触发

`did_write` 一次性。而且第 10 章那道"读后写"守卫在 ch12 也不存在冲突——`ch12` 的 agent 挂了 `Read`，第一次写入会先读。

## 7. 验收自检

| # | 检查项 | 结果 |
|---|---|---|
| 1 | 8012 起得来，8013 慢速实例可共存 | ✓ |
| 2 | 允许一次 → `state=success` + `notes.md` 41B / 8:28:41 | ✓ |
| 3 | 拒绝 → `state=denied`，无 `error` 帧，文件不变 | ✓ |
| 4 | 提问 → 答案回填进 `input`，`state=success`，`ask_1` | ✓ |
| 5 | 跑动中中断 → `finished_reason=interrupted` | ✓ |
| 6 | 挂起时中断 → `已放弃本次确认` + `state=interrupted` | ✓ |
| 7 | 上述四条路径的 `done` 都正常到达 | ✓ |
| 8 | 无 key 出现在任何输出里 | ✓ |

## 8. 学习心得

这一章的关键词是"同一件工具、四种结局"。`/api/confirm` 里 `confirmed = decision != "deny"` 一行，就把允许和拒绝合成了一条路；`input` 覆盖参数一行，又顺手把提问接进来。设计上省下来的东西，正好是后面加功能时不用重写的东西。

"中断必须先判断挂起"这条也很值得抄。看上去 `cancel()` 能停掉一切，但挂起时的任务在等一个不会来的答复，直接 cancel 会让框架缺一次收尾；发 `UserInterruptEvent` 才是"用户主动放弃"的正确语义。状态和语义对不上，后面查日志时最难查。

## 9. 参考资料

* 课程页：<https://datawhalechina.github.io/mini-workbuddy/12-%E4%BA%A4%E4%BA%92%E9%97%AD%E7%8E%AF.html>
* 官方仓库：<https://github.com/datawhalechina/mini-workbuddy>
* 课程代码：`code/ch12/`（`server.py` / `runtime.py` / `fake_model.py` / `ask_user.py` / `app.js`）
* `ToolCallBlock` 与 `ConfirmResult`（AgentScope 文档）：<https://github.com/agentscope-ai/agentscope>
* HTTP 409 的语义（冲突而非错误）：<https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Status/409>
