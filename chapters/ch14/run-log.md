# 第 14 章运行记录

> 时间：2026-12-30 09:35
> 机器：Windows / PowerShell 7
> 目录：`C:\Users\<your-username>\mini-workbuddy\code\ch14`
> 模式：`MOCK=1`（脚本默认），`MOCK_DELAY=0.02`

## 1. 执行

```
PS C:\...\ch14> C:\Users\<your-username>\.venv\Scripts\python.exe .\checkup.py
模式：假模型（MOCK=1）
工作目录：C:\Users\<your-username>\Doubao\chats\2026-12-15\new-chat
------------------------------------------------------------------------
  1/6  对话    ✓  21 帧，180/3 tok
  2/6  工具    ✓  C:\Users\<your-username>\mini-workbuddy\code\ch12\sandbox\notes.md 41 字节
  3/6  拒绝    ✓  拒绝生效，文件未创建
  4/6  中断    ✓  停在 5 帧，上下文保留 2 条
  5/6  状态    ✓  1805 字节 / 2 条消息
  6/6  记账    ✓  1 行，180 tok，¥0.000384
------------------------------------------------------------------------
六项全过。
```

## 2. 每项对应的章节

| 项 | 验的章 | 判据 |
|---|---|---|
| 1/6 对话 | 第 10 章 | `TEXT_BLOCK_DELTA` 存在、`REPLY_END.finished_reason == completed`、`MODEL_CALL_END` 有 token |
| 2/6 工具 | 第 12 章 | 先删目标文件 → 允许 → `TARGET.exists()` 且 41 字节 |
| 3/6 拒绝 | 第 12 章 | 先删 → 拒绝 → `not TARGET.exists()` |
| 4/6 中断 | 第 12 章 | `task.done()` 为假时动手 → `interrupted` → 上下文 ≥ 1 条 |
| 5/6 状态 | 第 9 章 | `to_json` → 读回 → 消息数不变、权限模式不变 |
| 6/6 记账 | 第 13 章 | `cost > 0`，`summary.input_tokens == models[-1].input_tokens` |

## 3. 账本

```
PS C:\...\ch14> Get-ChildItem .\logs
    Name           Length
    ----           ------
    checkup.jsonl    ...
```

脚本开头 `LOG.unlink(missing_ok=True)`，本文件是本轮新建。

## 4. 异常与处置

| # | 现象 | 定位 | 处置 |
|---|---|---|---|
| 1 | 工作目录不在 `ch14` | 在聊天工作区里执行 | 脚本用 `HERE` 绝对定位，无需改 |
| 2 | 若第 3 项失败 | 第 2 项刚写出的文件没删 | 两项各自 `unlink` 已处理 |
| 3 | `--real` 未跑 | 需要 key，可能限流 | 记录中注明未验证 |

## 5. 结果分析

* **六项 = 前十三章的接口契约**：帧结构、工具落地、权限拒绝、中断语义、状态往返、记账一致性，各一条断言。
* **顺序敏感已处理**：工具项与拒绝项共用 `ch12\sandbox\notes.md`，各自先清理现场。
* **数字可复算**：41 字节、1805 字节、¥0.000384 都能在同章笔记里找到来源。
* **未覆盖**：`--real` 真模型模式；第 11 章的界面渲染；第 13 章的成本面板界面（本章只验数据层）。
