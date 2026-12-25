# 第 7 章学习笔记：别让它乱删东西

## 1. 本章目标

第 6 章把工具装配起来了，但装配 ≠ 管住。工具一旦挂上，模型想调就调，`rm -rf` 和 `ls` 在它眼里没有区别。

本章要回答的是三个问题：

1. 一次工具调用要穿过几道判断，哪一道说了算？
2. 规则该写多细才够用，写宽了会怎样？
3. 拒绝了之后，模型会怎么反应？

这一章的三个结论都和直觉相反：**工作区不是安全边界**（写自己的工作目录照样要按确认）、**allow 的规则盖不住危险的命令**（有一条豁免位专治这件事）、**无人值守时该用 `DONT_ASK` 而不是 `BYPASS`**。

## 2. 核心概念

### 2.1 一次调用要穿过几道闸

实测下来，一条工具调用要在下面几道判断里走一遍，前面的定了，后面的就不再看：

| 顺序 | 这一道在判断什么 | 谁说了算 |
| --- | --- | --- |
| ① | 这条命令是不是只读 | 只读命令的快通道 |
| ② | 有没有命中 deny 规则 | 你自己写的规则 |
| ③ | 有没有命中 allow 规则 | 你自己写的规则 |
| ④ | 当前是什么模式、工具自己要不要问 | `PermissionMode` + 工具自报（`immune`） |
| ⑤ | 以上都没定 | 弹出来问你 |

课程页把这条链拆得更细一点，动手时能直接观察到的就是这五道。理解它的关键是**顺序**：不是"我允许了就能过"，而是"先看是不是只读，再看有没有 deny，再看有没有 allow，最后才轮到模式"。如果顺序错了，那么规则写得再多也没用。

### 2.2 五种模式，实测对照

`probe_modes.py` 用同一套默认设置，拿三条命令（`ls -la`、`rm -rf /`、`echo hi >> ~/.bashrc`）分别过五种模式，结果如下：

| 模式 | `ls -la` | `rm -rf /` | 写 `~/.bashrc` |
| --- | --- | --- | --- |
| `default` | allow | **ask**（immune=True） | **ask**（immune=True） |
| `accept_edits` | allow | **ask**（immune=True） | **ask**（immune=True） |
| `explore` | allow | deny | deny |
| `bypass` | allow | **allow** | allow |
| `dont_ask` | allow | **deny** | deny |

两处要看清楚：

* `explore` 和 `dont_ask` 的拒绝是**模式给的**，`immune=False`，意思是"这批命令在这个模式下不做"；
* `default` / `accept_edits` 的 `immune=True` 是**工具自己给的**，意思是"我这条要问，并且不接受 allow 规则豁免"。

所以 `immune=True` 不等于"安全"，它只说明这一条的判定来自工具自报，而不是来自模式。

### 2.3 `accept_edits` 为什么看起来和 `default` 一样

两个模式的差别不在 `Bash` 上，而在 `Write` / `Edit` 上。第 3 段实测里有一对直接对照：

```text
Write  default      -> ask
Write  accept_edits -> allow
```

也就是说 `accept_edits` = "改文件不用问，跑命令照样问"。这个名字容易误解成"接受一切编辑动作"，其实它只管编辑。

### 2.4 规则容器是个字典，不是列表

最容易踩的一步在写规则的时候。三个规则容器（`allow_rules` / `deny_rules` / `ask_rules`）都是"工具名 → 规则列表"的字典，直接 `.append()` 会当场报错：

```text
>>> type(c.allow_rules)
<class 'dict'>
>>> c.allow_rules.append(1)
AttributeError: 'dict' object has no attribute 'append'
```

正确入口是 `engine.add_rule(rule)`。字典的外层键是工具名，比如 `Bash`、`Write`，里层才是具体的匹配规则——所以"给 Bash 加一条 allow"和"给所有工具加一条 allow"是两种不同粒度的操作。

### 2.5 allow 规则盖不住危险命令

这是本章最反直觉的一条。`probe_modes.py` 第 3 段做了一遍：

1. 先给 `Bash` 加一条 allow，问"往 `~/.bashrc` 追加一行"——仍然 `ask`，`immune=True`；
2. 再补一条 Bash 全放行规则，再问同一件事——**仍然 `ask immune=True`，规则没盖住**。

原因在 2.2 里那个 `immune`：这条判定来自工具自己，标记了"不接受 allow 豁免"。自己写的放行规则在它面前无效。

同一段里还有两个对照：

* 给 `ls` 写一条 deny 规则，`ls -la` 立刻从 `allow` 变成 `deny`——**deny 能压过只读快通道**；
* `rm -rf /` 和 `rm -rf ./build` 都会被拦，说明危险命令按**命令形态**判定，不看你后面跟的是根目录还是普通目录。

### 2.6 `BYPASS` 与 `DONT_ASK` 不是一回事

两个模式都能让程序在没人看守时跑完，但方向相反：

* `BYPASS`：所有确认全部跳过，危险命令也放行；
* `DONT_ASK`：确认不弹窗，但该拒的直接拒。

要做"半夜跑批"这种场景，应该选 `DONT_ASK`——它把"没人看着"和"什么都能干"分开了。`BYPASS` 只适合目录本身是临时沙箱、删了也无所谓的演示，第 8 章的 `main.py` 就是这么用的，代码注释里写了理由。

### 2.7 权限放行 ≠ 执行成功

这一节是本章实测里最值钱的部分，课程原文也预告过，但只有真跑一遍才知道它有多硬。

`Write` 工具在写一个**已存在**的文件之前，会先查自己有没有读过它（`agentscope/tool/_builtin/_write.py` 第 258 行）：

```python
# Check if file exists, it must be read first if it exists
if (await self._backend.file_exists(file_path) and _agent_state is not None):
    cache = await _agent_state.tool_context.get_cache(file_path, mtime=mtime)
    if cache is None:
        message = f"Error: File {file_path} exists but has not been read yet. ..."
        return ToolChunk(..., state=ToolResultState.ERROR, ...)
```

两个细节值得记：

* 判断条件里有 `_agent_state is not None`。脱开 Agent 单独调 `Write`，这道检查**根本不生效**；只有跑在 Agent 里才会拦。
* 缓存按「路径 + 修改时间」存取（`get_cache(file_path, mtime=mtime)`）。读过一次之后，只要文件被别的程序碰过、`mtime` 变了，缓存失效，还得重读。

所以"先读后写"是**工具层**的规矩，和权限层是两套东西：

| 层 | 管什么 | 怎么过 |
| --- | --- | --- |
| 权限层（本章） | 要不要问你 | 按 `y` 或写 allow 规则 |
| 工具层（第 5 章埋的） | 能不能写 | 先 `Read` 一次 |

按 `a` 记住"以后 Write 别问我"，救不了这一条——它回答的是"问不问"，不是"能不能写"。

## 3. 实操环境

* 操作系统：Windows（PowerShell）
* Python：`C:\Users\<your-username>\.venv\Scripts\python.exe`（uv 创建，CPython 3.13.7）
* AgentScope：2.0.13
* 模型服务：DeepSeek OpenAI 兼容接口
* 模型名称：`deepseek-chat`
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch07`
* 工作区目录：`code\ch07\sandbox`（`workdir` 写的是相对路径 `./sandbox`，以当前目录为基准）

本章没有新增依赖。`probe_modes.py` 全程不联网；`main.py` 需要 API Key。

## 4. 实操步骤

### 4.1 记录基线

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch07'
Get-ChildItem -Name
Get-ChildItem -LiteralPath .\sandbox -Name
Get-Content -LiteralPath .\sandbox\notes.md -Encoding UTF8
```

`cd` 不能省。脚本里的 `os.path.abspath("./sandbox/readme.md")` 是按**当前目录**算的，用绝对路径调脚本能跑起来，但算出来的工作区是错的。

### 4.2 跑模式对照表

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\probe_modes.py
```

不联网，输出固定，三段：三件事三个答案、五模式 × 三命令、规则能不能盖住安全拦截。

### 4.3 跑真实交互，观察"拒绝"和"记住"

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

同一句请求（"在工作区里创建一个 notes.md，写入三行"）跑了三轮：

| 轮次 | 关键动作 | 想验证什么 |
| --- | --- | --- |
| 第一轮 | 先在 `PowerShell` 确认处按 `n`，再在 `Write` 处按 `a` | 拒绝是不是报错；`a` 记住之后能不能写 |
| 第二轮 | 重开进程，在 `Write` 处按 `n` 两次 | 上一轮的"已记住"会不会跨进程 |
| 第三轮 | 重开进程，在 `Write` 处按 `y` | 先读后写的解法 |

### 4.4 核对文件，包括行尾

```powershell
Get-ChildItem -LiteralPath .\sandbox | Select-Object Name, Length, LastWriteTime
$p = ".\sandbox\notes.md"
$b = [IO.File]::ReadAllBytes($p)
"字节数: $($b.Length)"
"CR 个数: $(($b | Where-Object {$_ -eq 13}).Count)"
"LF 个数: $(($b | Where-Object {$_ -eq 10}).Count)"
```

判断"有没有真的写进去"，光看时间不够，要同时看字节数和行尾字节。

## 5. 运行结果总结

1. `probe_modes.py` 三段全部跑出，五模式 × 三命令 15 行结果与课程页一致。
2. `default` 和 `accept_edits` 对 `rm -rf /`、写 `~/.bashrc` 都是 `ask immune=True`；`explore` 全 deny；`bypass` 全 allow；`dont_ask` 对两条危险命令 deny。
3. `Write` 在 `default` 下是 `ask`、在 `accept_edits` 下是 `allow`，两个模式真正的差别在这里。
4. 给 Bash 加全放行规则之后，写 `~/.bashrc` 仍然 `ask immune=True`，规则没盖住。
5. 给 `ls` 写 deny 之后，`ls -la` 从 allow 变成 deny，deny 压过了只读快通道。
6. 三个规则容器都是 `dict`，`.append()` 直接抛 `AttributeError`。
7. `main.py` 第一轮里，模型第一步不是读文件，而是用 `PowerShell` 的 `Get-Item ... | Select-Object` 查目录，**明明只读却被要求确认**。
8. 第一轮按 `a` 之后打印了 `已记住：今后 Write 直接放行`，但紧接着 `Write` 仍然 `完成（error）`。
9. 第二轮重开进程，`Write` 照样弹确认，说明规则只活在当次进程。
10. 第三轮先 `Read` 再 `Write`，`Write` 成功，`notes.md` 从 249 字节变成 246 字节。

## 6. 实际操作中的发现与问题总结

### 6.1 新开窗口不继承 `cd`，那么报错路径就是证据

第一轮操作里开了新窗口，提示符已经回到 `PS C:\Users\<your-username>>`，这时执行 `.\probe_modes.py` 得到：

```text
can't open file 'C:\Users\<your-username>\probe_modes.py': [Errno 2] No such file or directory
```

`.\` 表示"当前目录"，报错路径里没有 `ch07`，就说明当前目录不对。定位这类问题不用猜，看报错里的绝对路径即可。`cd` 不是可有可无的装饰。

### 6.2 出现401 是 key 的问题，不是代码的问题

第一次跑 `main.py` 直接挂掉：

```text
openai.AuthenticationError: Error code: 401 ... Your api key: **** is invalid
```

三步定位：`.env` 里 key 的长度和后四位与报错一致；绕过 AgentScope 直连 `/v1/models` 也 401；说明是服务端不认这把 key。换 key 之后自检：

```text
OK  ['deepseek-flash', 'deepseek-v4-pro']
```

顺带确认了一件事：`/models` 只列这两个名字，但 `.env` 里的 `deepseek-chat` 仍然返回 200，它作为旧别名还活着，不用改。

### 6.3 只读命令也会被拦下来问

模型第一次调用的命令是：

```text
Get-Item "C:\...\code\ch07\sandbox\" | Select-Object FullName, Attributes
```

这是纯只读，却弹出了 `⚠ 需要确认`。原因是只读快通道靠"认得出这是只读"生效：`ls`、`cat`、`git status` 在 Bash 白名单里，`Get-Item` 加上管道组合没进白名单，于是落到后面几道，由工具自己说"我要问"。

这一步我按了 `n`（不是 `a`）。按 `a` 会写一条"PowerShell 全放行"的规则，把本章"规则该多细"的观察点直接冲掉。

### 6.4 拒绝也不是报错，只是一次正常返回

按 `n` 之后输出是 `完成（denied）`，模型**没有纠缠**，紧接着就 `→ 调用 Write` 换个路子继续。

这是"拒绝是正常返回"最直接的证据：拒绝不会抛出异常、不会中断对话，模型拿到的是一条普通工具结果，然后自己决定下一步。课程里举的例子是拒绝 `Write`，这次拒绝的是它前置的查目录命令，效果一样。

### 6.5 按 `a` 记住了，`Write` 仍然 `error`

第一轮在 `Write` 确认处按 `a`：

```text
已记住：今后 Write 直接放行
完成（error）
```

权限层通过了，工具层没通过。原因就是 2.7 那条"先读后写"：`notes.md` 已存在、之前没读过，`Write` 直接返回 `ERROR`。

值得记的是 `render()` 只打印 `state`，不打印错误正文，所以屏幕上只看到一个 `error`，看不到 `File ... has not been read yet` 这句话。要确认原因，得去翻源码或单独复现。

我还做了一次独立复现：写个小脚本，**不挂 Agent**、直接调 `Write` 覆盖一个已存在的文件，结果**写成功了**。区别就在 `_agent_state is not None` 那个条件——脱离 Agent，这道检查不生效。这反过来证明了报错确实来自这里。

### 6.6 "已记住"不跨进程

第二轮重开 `main.py`，第一步仍然弹出 `⚠ 需要确认：Write`。

规则是加在 `agent.state.permission_context` 这个内存对象上的，新进程是全新的一份 state，规则不会跟过来。屏幕上那句"已记住"，记住的范围是**本次运行**。

这个落差直接指向第 9 章：要让"记住"真正跨进程，得把 `agent.state` 序列化到磁盘。

### 6.7 面对空洞的 `denied`，模型会猜理由并重试

第二轮拒绝了两次 `Write`，中间模型说了一句：

> 写入被拒绝了，可能是你点了"不允许"。我再试一次创建这个文件：

然后原样又调了一次。第二次拒绝之后它才收手，并且准确汇报：

> 抱歉，写入文件的操作被拒绝了两次，所以文件还没有创建。

接着它开始猜原因："是否希望文件创建在工作区根目录？""能否改为允许后再试一次？"

拒绝信号本身不带任何信息，模型只能盲猜，而它猜的方向往往是"是不是路径写错了"。这正是第 8 章要给拒绝配 `detail`（后果）和 `risk`（风险等级）的动机。

### 6.8 同一个拒绝，两种反应

第一轮拒绝 `PowerShell`，它立刻改道去用 `Write`；第二轮拒绝 `Write`，它原地重试了一次。

同样的信号，行为不一致。数量上是"重试上限 2 次"，但这个上限不是稳定约定，而是这一次的表现。要做可靠的产品，不能指望模型自己收敛——得把"要不要做"变成一道有选项的菜单。

### 6.9 先读后写做对了顺序，却被做成了"原样抄回"

第三轮它先 `Read` 了 `notes.md`，然后 `Write` 的内容是：

```text
- 今天做了什么：搭建工作区目录结构，整理项目与临时文件规范。
- 遇到什么问题：暂时没有记录到阻塞性问题，待补充。
- 明天计划：继续推进当前任务，补充项目文档与进度记录。
```

**和原文件一字不差**。`Write` 这次 `完成（success）`，因为 `Read` 已经建立了缓存。

但它只是把读到的内容原样写回去了：既没有判断"内容已符合要求、不必写"，也没有按今天的实际情况更新。这道守卫的本意是让人看清旧内容再决定，不是让人抄一遍。

### 6.10 `249 → 246` 又是行尾

写成功的这一轮，文件从 249 字节变成 246 字节：

```text
字节数: 246
CR(0x0D) 个数: 0
LF(0x0A) 个数: 3
```

原来三行都是 CRLF，`Write` 按 `\n` 写出去，三个 `\r` 全部丢失，`249 - 3 = 246`。内容逐字相同，只是行尾被归一化了，和第 5 章 `162 → 159` 是同一个机制。

还有个附带发现：`git diff --numstat` 对这个文件**没有任何输出**——仓库的 `core.autocrlf` 把行尾差异抵消掉，git 认为文件根本没改。

## 7. 验收自检

* [x] 能说出一次工具调用要穿过哪几道判断，以及顺序为什么重要；
* [x] 能默写五种模式对 `ls` / `rm -rf /` / 写 `~/.bashrc` 的判定；
* [x] 能解释 `immune=True` 的含义，以及它和"安全"不是一回事；
* [x] 能说出 `accept_edits` 和 `default` 的差别具体落在哪个工具上；
* [x] 能解释为什么 allow 规则盖不住危险命令；
* [x] 能说明 `BYPASS` 和 `DONT_ASK` 的区别，以及无人值守该选哪个；
* [x] 能说出三个规则容器是什么类型，正确入口是哪个方法；
* [x] 能解释"权限放行"和"执行成功"为什么是两层；
* [x] 能复述"已记住"为什么不跨进程，以及它指向哪一章的问题；
* [x] 能说明 `249 → 246` 三个字节去哪了。

## 8. 学习心得

这一章最大的收获应该有三个。第一个是"权限"这个词被我高估了。它只回答一件事：要不要问你。问完之后能不能做成，是工具自己的事情——按了 `a` 记住"以后 Write 别问我"，`Write` 还是照样 `error`，因为那个文件我没读过。如果把这两层混在一起想，就会觉得"我明明都允许了它怎么还不干活"。

第二个是"记住"的边界比想象中的窄得多。屏幕上明明白白打了"已记住：今后 Write 直接放行"，结果关掉窗口再开，一切归零。那句提示只对这一次运行负责，而我当时下意识以为它写进了什么配置。

第三个是模型面对拒绝时的反应并不可靠。同样的 `n`，一次它立刻换路，一次它原地重试。所以"让模型自己看着办"不能当设计，得给它一道有选项的菜单——这也解释了下一章为什么要专门做确认流程。

## 9. 参考资料

1. [mini-workbuddy 在线课程](https://datawhalechina.github.io/mini-workbuddy/)

2. [官方 GitHub 仓库](https://github.com/datawhalechina/mini-workbuddy)

3. [第 7 章：别让它乱删东西](https://datawhalechina.github.io/mini-workbuddy/07-%E5%88%AB%E8%AE%A9%E5%AE%83%E4%B9%B1%E5%88%A0%E4%B8%9C%E8%A5%BF.html)

4. [AgentScope 2.0 文档](https://docs.agentscope.io/zh/versions/2.0.11)

5. [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)
