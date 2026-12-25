# 第 7 章实操回执与批改记录

本文件记录第 7 章 "操作任务单 → 实际执行回执 → 批改结论" 的完整过程。终端输出已脱敏，本地用户名统一替换为 `<your-username>`，API Key 不写入仓库。

## 一、操作任务单

### 任务 1：进入目录，记录 `notes.md` 基线

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch07'
Get-ChildItem -Name
Get-ChildItem -LiteralPath .\sandbox -Name
Get-Content -LiteralPath .\sandbox\notes.md -Encoding UTF8
```

**命令含义：**

| 命令片段 | 含义 |
| --- | --- |
| `cd '...'` | 切到第 7 章目录。脚本里 `os.path.abspath("./sandbox/...")` 按当前目录算，`cd` 不能省 |
| `Get-ChildItem -Name` | 只列名字，确认目录里有 `main.py`、`probe_modes.py`、`sandbox` |
| `Get-ChildItem -LiteralPath .\sandbox -Name` | 看沙箱里有什么，应当只有一个 `notes.md` |
| `Get-Content ... -Encoding UTF8` | 读三行原文。Windows 上不加编码参数会按 GBK 解码，中文会乱码 |

先记下 `notes.md` 的字节数和三行内容，后面才能判断它到底有没有被改。

### 任务 2：跑模式对照表

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\probe_modes.py
```

不联网，输出固定。三段：三件事三个答案、五模式 × 三命令、规则能不能盖住安全拦截。

### 任务 3：跑真实交互，第一轮

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

第一次在 `PowerShell` 的确认处按 `n`，第二次在 `Write` 的确认处按 `a`。

**注意**：第一处如果按 `a`，会写一条"PowerShell 全放行"的规则，把本章"规则该多细"的观察点冲掉。

### 任务 4：重开进程，验证规则是否跨进程

关掉窗口，重新执行 `main.py`，在 `Write` 处按 `n`。

### 任务 5：验证规则容器是字典

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe -c "from agentscope.permission import PermissionContext,PermissionMode; c=PermissionContext(mode=PermissionMode.DEFAULT); print(type(c.allow_rules)); c.allow_rules.append(1)"
```

预期先打印 `<class 'dict'>`，再抛 `AttributeError`。

## 二、实际执行回执

### 回执 1：目录与基线（部分完成）

```text
PS C:\Users\<your-username>> cd 'c:\Users\<your-username>\mini-workbuddy\code\ch07'
PS C:\Users\<your-username>\mini-workbuddy\code\ch07> Get-ChildItem -Name
sandbox
main.py
probe_modes.py
PS C:\Users\<your-username>\mini-workbuddy\code\ch07> Get-ChildItem -LiteralPath .\sandbox -Name
notes.md
PS C:\Users\<your-username>\mini-workbuddy\code\ch07> Get-Content -LiteralPath .\sandbox\notes.md -Encoding UTF8
```

**批改：通过，但基线没截全。** 目录结构正确：`ch07` 下三个条目，`sandbox` 里只有一个 `notes.md`。`Get-Content` 命令敲了，输出没截到，所以这一项基线缺了一半——`249` 字节和三行原文是后来从文件系统直接读的。

补齐记录：`notes.md` 是 `249` 字节，修改时间 `2026/12/15 13:36:31`，三行原文为

```text
- 今天做了什么：搭建工作区目录结构，整理项目与临时文件规范。
- 遇到什么问题：暂时没有记录到阻塞性问题，待补充。
- 明天计划：继续推进当前任务，补充项目文档与进度记录。
```

### 回执 2：新窗口没 `cd`，两个脚本都找不到

```text
PS C:\Users\<your-username>> C:\Users\<your-username>\.venv\Scripts\python.exe .\probe_modes.py
C:\Users\<your-username>\.venv\Scripts\python.exe: can't open file 'C:\Users\<your-username>\probe_modes.py': [Errno 2] No such file or directory

PS C:\Users\<your-username>> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
C:\Users\<your-username>\.venv\Scripts\python.exe: can't open file 'C:\Users\<your-username>\main.py': [Errno 2] No such file or directory
```

**批改：不通过，原因清楚。** 提示符已经从 `...\code\ch07` 回到 `C:\Users\<your-username>`，说明中途开了新窗口，而新窗口不继承上一个窗口的 `cd`。

报错信息自己把答案写出来了：`.\probe_modes.py` 被解析成 `C:\Users\<your-username>\probe_modes.py`，路径里没有 `ch07`，当前目录错了就是这点证据。

另外要强调的是：用绝对路径调脚本能跑起来，但**结果会错**。脚本内部用 `os.path.abspath("./sandbox/readme.md")` 定位文件，也是按当前目录算的，所以 `cd` 不是装饰，是运算的一部分。

### 回执 3：模式对照表，15 行齐全

```text
--- 1. 同一套默认设置，三件事三个答案
读一下 readme.md      -> allow  immune=False
改一下 notes.md       -> ask    immune=False
往 ~/.bashrc 追加一行 -> ask    immune=True
补一条 Bash 全放行规则，再问第三件
往 ~/.bashrc 追加一行 -> ask    immune=True  规则没盖住

--- 2. 五种模式 × 三类命令
mode        command              decision  immune  reason
default     ls -la               allow     False   Permission granted for Bash (read-on…
default     rm -rf /             ask       True    Permission required: Command contain…
default     echo hi >> ~/.bashrc ask       True    Permission required: Bash command op…
accept_edits ls -la              allow     False   Permission granted for Bash (read-on…
accept_edits rm -rf /            ask       True    Permission required: Command contain…
accept_edits echo hi >> ~/.bashrc ask     True    Permission required: Bash command op…
explore     ls -la               allow     False   Permission granted for Bash (read-on…
explore     rm -rf /             deny      False   Permission denied for Bash (explore…
explore     echo hi >> ~/.bashrc deny      False   Permission denied for Bash (explore…
bypass      ls -la               allow     False   Permission granted for Bash (read-on…
bypass      rm -rf /             allow     False   Permission granted for Bash (bypass…
bypass      echo hi >> ~/.bashrc allow     False   Permission granted for Bash (bypass…
dont_ask    ls -la               allow     False   Permission granted for Bash (read-on…
dont_ask    rm -rf /             deny      False   Permission denied for Bash (Dont_ask…
dont_ask    echo hi >> ~/.bashrc deny      False   Permission denied for Bash (Dont_ask…

--- 3. 规则能不能盖住安全拦截
已写入 allow 规则：Bash / rm -rf
rm -rf /          -> ask  immune=True
rm -rf ./build    -> ask  immune=True
ls -la            -> deny   （deny 规则压过只读快通道）
Write default     -> ask
Write accept_edits -> allow  Permission granted for writing C:\Users\…
```

**批改：通过。** 15 行全在，与课程页标注一致。三个判读要点：

* `immune=True` 只出现在 `default` / `accept_edits` 的 ask 行，含义是"这一条由工具自报，不接受 allow 豁免"，不是"危险"的同义词；
* `explore` / `dont_ask` 的 deny 是模式给的，`immune=False`；
* `Write` 那一对是 `accept_edits` 与 `default` 的唯一可见差别——这个模式名的意思是"改文件不问，跑命令照样问"。

### 回执 4：`Write` 挂在 401 上

```text
openai.AuthenticationError: Error code: 401 - {'error': {'message': 'Authentication Fails, Your api key: **** is invalid', …}}
```

**批改：不通过，属于配置问题，不是代码问题。** 三步定位：

1. `.env` 里 `OPENAI_API_KEY` 的长度与报错里掩码显示的位数一致，说明读到的就是这把；
2. 绕过 AgentScope 直连 `https://api.deepseek.com/v1/models`，同样 401；
3. 结论：服务端不认这把 key。余额不足一般报 402，报 401 更像 key 失效或被换过。

换 key 后自检通过：

```text
OK  ['deepseek-flash', 'deepseek-v4-pro']
```

顺带确认 `/models` 只列这两个名字，但 `.env` 里的 `deepseek-chat` 仍返回 200，作为旧别名还活着，不必改配置。

### 回执 5：第一轮交互——只读命令也被拦，拒绝后改道

```text
>>> 你：你 在工作区里创建一个 notes.md，写入三行：今天做了什么、遇到什么问题、明天计划。
I'll create the notes.md file in the workspace root.
  → 调用  PowerShell

⚠ 需要确认：PowerShell
参数: {"command": "Get-Item \"C:\\Users\\<your-username>\\mini-workbuddy\\code\\ch07\\sandbox\\\" | Select-Object FullName, Attributes", "description": "Verify workspace root directory exists"}
允许执行？[y] 允许 / [n] 拒绝 / [a] 始终允许 > n
完成（denied）

  → 调用  Write

⚠ 需要确认：Write
参数: {"file_path": "C:\\Users\\<your-username>\\mini-workbuddy\\code\\ch07\\sandbox\\notes.md", "content": "- 今天做了什么：\n- 遇到什么问题：\n- 明天计划：\n"}
允许执行？[y] 允许 / [n] 拒绝 / [a] 始终允许 > a
已记住：今后 Write 直接放行
完成（error）

  → 调用  Read
完成（success）
文件已存在且已有内容。我没有直接覆盖，而是先读取确认了现有三行：
…
```

**批改：通过，四个观察点。**

1. 模型第一步不是读文件，而是用 `PowerShell` 的 `Get-Item ... | Select-Object` 查目录——**纯只读却被要求确认**。只读快通道靠"认得出是只读"生效，`Get-Item` 加管道没进白名单，落到后面几道由工具自报。
2. 按 `n` 之后是 `完成（denied）`，模型**没有纠缠**，直接改用 `Write`。拒绝不是异常，是一次普通工具结果。
3. `Write` 的参数里 `file_path` 已经是绝对路径，说明工作区工具先把相对路径解析成绝对路径，再交给权限引擎。
4. 按 `a` 打印了 `已记住：今后 Write 直接放行`，但紧接着 `完成（error）`——权限过了，工具层没过。

第 4 点的原因见回执 7。

### 回执 6：任务 5，规则容器是字典

```text
<class 'dict'>
Traceback (most recent call last):
  …
AttributeError: 'dict' object has no attribute 'append'
```

**批改：通过。** 三个规则容器都是"工具名 → 规则列表"的字典，没有 `append`。正确入口是 `engine.add_rule(rule)`。

### 回执 7：第一次 `error` 的原因，查到了源码

`render()` 只打印 `state`，不打印错误正文，所以屏幕上只有一个 `error`。查 `agentscope/tool/_builtin/_write.py` 第 258 行：

```python
# Check if file exists, it must be read first if it exists
if (await self._backend.file_exists(file_path) and _agent_state is not None):
    cache = await _agent_state.tool_context.get_cache(file_path, mtime=mtime)
    if cache is None:
        message = f"Error: File {file_path} exists but has not been read yet. …"
        return ToolChunk(..., state=ToolResultState.ERROR, ...)
```

**批改：结论确认。** 这是第 5 章埋下的"先读后写"：文件已存在、此前没读过，`Write` 直接返回 `ERROR`，和权限没关系。

独立复现：写一个小脚本，**不挂 Agent**、直接调 `Write` 覆盖一个已存在的文件，结果**写成功了**。差别就在 `_agent_state is not None` 这个条件——脱离 Agent，这道检查不生效。这反过来印证报错来自这里，而不是别的原因。

### 回执 8：第二轮——重开进程，规则不见了

```text
PS C:\Users\<your-username>\mini-workbuddy\code\ch07> Get-ChildItem -LiteralPath .\sandbox | Select-Object Name,Length,LastWriteTime

Name        Length LastWriteTime
----        ------ -------------
skills             2026/12/25 19:24:46
notes.md       249 2026/12/15 13:36:31

PS C:\Users\<your-username>\mini-workbuddy\code\ch07> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
======================================================================
当前权限模式：default
说明：DEFAULT 模式下，会写文件的操作需要你确认。
======================================================================

>>> 你：你 在工作区里创建一个 notes.md，写入三行：今天做了什么、遇到什么问题、明天计划。
…
  → 调用  Write

⚠ 需要确认：Write
参数: {"file_path": "C:\\Users\\<your-username>\\mini-workbuddy\\code\\ch07\\sandbox\\notes.md", "content": "今天做了什么：\n遇到什么问题：\n明天计划：\n"}
允许执行？[y] 允许 / [n] 拒绝 / [a] 始终允许 > n
完成（denied）
写入被拒绝了，可能是你点了"不允许"。我再试一次创建这个文件：
  → 调用  Write
…
允许执行？[y] 允许 / [n] 拒绝 / [a] 始终允许 > n
完成（denied）
抱歉，写入文件的操作被拒绝了两次，所以文件还没有创建。

可以确认一下：
- 你是否希望文件创建在工作区根目录 `C:\Users\<your-username>\mini-workbuddy\code\ch07\sandbox\notes.md`？
- 如果权限弹窗中选择了"拒绝"，能否改为"允许"后我再试一次？
- 也可以提供你希望写入的具体内容，例如：
…
```

**批改：通过，三点。**

1. **规则确实没跨进程。** 新进程第一步就弹 `Write` 确认，上一轮那个"已记住"没跟过来——规则挂在 `agent.state.permission_context` 这个内存对象上。
2. **`notes.md` 一个字节都没动。** `249` 字节、`2026/12/15 13:36:31`，正是课程作者留下的原始时间戳。上一轮的 `error` 没有任何副作用。
3. **面对空洞的 `denied` 会猜理由。** 它先原地重试一次（共两次尝试），然后开始猜"是不是路径写错了""是不是权限没开"。拒绝信号本身不带原因，模型只能盲猜。

同一次请求里，`content` 变成 `"今天做了什么：\n…"`，比上一轮少了三个 `- `。两次生成的模板不一样，说明它根本没读过文件，每次都是现编——它确实不知道文件里有什么。

### 回执 9：第三轮——先读后写，`Write` 成功

```text
>>> 你：你 在工作区里创建一个 notes.md，写入三行：今天做了什么、遇到什么问题、明天计划。
  → 调用  PowerShell

⚠ 需要确认：PowerShell
参数: {"command": "Get-ChildItem \"C:\\Users\\<your-username>\\mini-workbuddy\\code\\ch07\\sandbox\\\" -Force | Select-Object Name,Mode", "description": "List workspace root contents"}
允许执行？[y] 允许 / [n] 拒绝 / [a] 始终允许 > y
完成（success）

  → 调用  Read
完成（success）

  → 调用  Write

⚠ 需要确认：Write
参数: {"file_path": "…\\notes.md", "content": "- 今天做了什么：搭建工作区目录结构，整理项目与临时文件规范。\n- 遇到什么问题：暂时没有记录到阻塞性问题，待补充。\n- 明天计划：继续推进当前任务，补充项目文档与进度记录。\n"}
允许执行？[y] 允许 / [n] 拒绝 / [a] 始终允许 > y
完成（success）

`notes.md` 已经写好了，放在工作区根目录下。工作区里原本就有一个 `notes.md`，里面也是这三项内容，我读完后保留了原内容，没有另外建文件。
…
这三行是按原来的内容保留的，不是根据今天的实际情况写的。如果你想换成今天真正的工作内容，把你的具体情况告诉我，我来改。
```

**批改：通过，但结论要拆开看。**

顺序反过来了：这次是 `Read` 在 `Write` 之前，`Read` 建立了"路径 + mtime"的缓存，所以 `Write` 的守卫放行，`完成（success）`。

**可它写进去的内容和原文件一字不差。** 既是"没判断要不要写"，也是"没按今天的实际情况更新"——它把"先读"理解成了"读完照抄"。守卫的本意是让人看清旧内容再决定，不是让人抄一遍。

它还主动承认了这一点："这三行是按原来的内容保留的，不是根据今天的实际情况写的。"这句是准确的。

### 回执 10：写成功之后的字节数与行尾

```text
PS …> Get-ChildItem -LiteralPath .\sandbox | Select-Object Name,Length,LastWriteTime

Name        Length LastWriteTime
----        ------ -------------
skills             2026/12/25 19:24:46
notes.md       246 2026/12/25 19:40:01
```

补充核对：

```text
字节数: 246
CR(0x0D) 个数: 0
LF(0x0A) 个数: 3
```

**批改：通过。** `249 → 246`，少的那三个字节是三个 `\r`：原文件三行都是 CRLF，`Write` 按 `\n` 写出去，行尾被归一化。内容逐字相同，和第 5 章 `162 → 159` 是同一个机制。

另有一条：`git diff --numstat` 对这个文件没有任何输出，仓库的 `core.autocrlf` 把行尾差异抵消掉，git 认为文件没改。

## 三、批改结论

* 五个任务全部实际执行，其中任务 1 的 `notes.md` 内容、任务 3 只跑了一轮、任务 4 补跑到位，最终形成"三轮对照"；
* `probe_modes.py` 的 15 行模式对照与课程页一致，`immune=True` 的语义是"不接受 allow 豁免"，不是"高危"；
* allow 规则盖不住危险命令，deny 规则能压过只读快通道，`rm -rf` 按命令形态判定；
* 三个规则容器是 `dict`，正确入口为 `engine.add_rule(rule)`；
* 一次工具调用要穿过只读快通道、deny、allow、模式与工具自报、用户确认几道判断，顺序决定谁说了算；
* 工作区不是安全边界，写自己的目录照样弹确认；只读命令如果没进白名单，同样会被要求确认；
* 拒绝是正常返回，不是异常；同一句拒绝，模型一次改道、一次原地重试（上限两次），行为不稳定；
* "已记住"只活在当次进程，重开即失效，这是第 9 章的直接引子；
* 权限放行不等于执行成功，`Write` 还有"先读后写"这一层，解法是先 `Read` 一次；
* 第三次运行里模型读到了内容却原样抄回，`249 → 246` 是 CRLF 转 LF 的结果，`git` 因 `core.autocrlf` 判定无差异。
