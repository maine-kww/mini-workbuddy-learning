# 第 5 章学习笔记：装进一个工作区

## 1. 本章目标

第 4 章那个手写的 `safe_path` 只解决了一半问题，还留下两个 bug。本章换一条路：不再让每个工具各自校验一遍路径，而是先划一块地，再让所有工具都在这块地里启动。

回答三个问题：

1. 工作区到底提供了什么？
2. 它管得住什么，管不住什么？
3. 为什么"锚点"和"笼子"不是一回事？

## 2. 核心概念

### 2.1 上一章留下的两个 bug

`safe_path` 的逻辑本身没问题：把模型给的路径和根目录拼起来，`resolve()` 展开 `..` 和软链接，再校验一次有没有越界。问题出在两处：

**第一个是 `Bash` / `PowerShell`。** 它收的不是路径，是一整条命令，`cd /` 一句就出去了，按路径校验对它完全无效。

**第二个是每个工具都得自己拦一遍。** `Read`、`Write`、`Edit`、`Glob`、`Grep`，漏掉哪个，bug 就出在哪个身上。

这两种做法是**代码级**的：工具本身是不动的，外面裹了一层校验，路径进来时看一眼，越界了就拒绝。

本章换的是**环境级**做法：边界不写在每个工具里，而写在工具运行的那个文件系统上。shell 里 `cd /` 之后能看见什么，由执行环境决定，不由提示词决定。

### 2.2 工作区不是文件夹，是运行环境

`Workspace` 在 AgentScope 里提供的不是"一个目录"，而是四样东西：

| 提供什么 | 落点 | 作用 |
| --- | --- | --- |
| 工具 | `Toolkit` | 按平台给一套读写搜跑的工具，都绑在同一个后端上 |
| 技能 | `skills/` | 放 Markdown 指令集，按需查阅 |
| 卸载 | `sessions/`、`data/` | 上下文装不下的原文落到这里，需要时再翻 |
| 提示 | `get_instructions()` | 自动生成的环境说明，要你手动拼进 `system_prompt` |

把它理解成"文件夹"会漏掉后三样：技能目录、上下文出口、环境说明，都不是一个目录能给的。

### 2.3 三种强弱不同的隔离

同一个名字底下，隔离强度差得很远：

| 做法 | 边界写在哪儿 | 谁在生效 | 本章用的是哪个 |
| --- | --- | --- | --- |
| 代码级 `safe_path` | 每个工具的入口 | 你自己的代码 | 第 4 章 |
| 环境级 `LocalWorkspace` | 工具运行的那个后端 | 执行环境 | 本章 |
| 沙箱（`DockerWorkspace` 等） | 容器与宿主机之间 | 操作系统 | 备选，API 基本一样 |

选哪个，取决于你不信任模型到什么程度。`LocalWorkspace` 适合本地开发和教学：所以他的优点是快、直观，生成的文件能够直接用编辑器打开看。但只要这个 Agent 会接收来自他人的输入，就该换成管控更强的隔离——容器里 `rm -rf /` 只是删掉一个容器，本机上 `rm -rf /` 是另一件事。

### 2.4 `LocalWorkspace` 是锚点，不是笼子

它对边界只做一件事：给工具一个起点。shell（Windows 上是 `PowerShell`）在这个目录里启动，相对路径从这里算。所以模型敲 `ls`、敲 `python fizz.py`，看见的确实是工作区里的东西。

但这个笼子不结实：

- 对 `Read` / `Write` **无效**，那两个工具只收绝对路径，传个 `README.md` 过去，它回你一句 `file_path must be an absolute path`；
- 对 shell 里的 `cd /`、`cat /etc/passwd` **无效**，那是命令不是路径；
- 它不做进程隔离，也就在系统层面拦不住任何东西。

| 想拦的 | 本地这层 | 真正靠什么 |
| --- | --- | --- |
| 相对路径（`ls`、`python fizz.py`） | 天然落在工作区，不用拦 | 锚点 |
| shell 里的 `cd /`、读系统文件 | 拦不住 | 容器 |
| `Read` 传绝对路径 | 拦不住，工具照开 | deny 规则（第 7 章） |

上一章那两个 bug，第二个换了个形态：工具不再由你手写，入口统一到工作区，将来加约束可以只改后端这一处；但本地后端本身不做边界检查，所以这不等于已经拦住了。第一个 bug 仍然没解决，这一层做不到。

### 2.5 工具由工作区按平台提供

不再手写 `Read()`、`Write()`、`Bash()`。`await workspace.list_tools()` 一行，按当前平台给一套：

```text
Windows：['PowerShell', 'Edit', 'Glob', 'Grep', 'Read', 'Write']
macOS / Linux：['Bash', 'Edit', 'Glob', 'Grep', 'Read', 'Write']
```

同一份代码跨平台可用，这是工作区抽象带来的好处之一。shell 工具的 `cwd` 锚在 `workdir`，读写走工作区的后端；后端是"你家那块盘"还是"容器里的盘"，取决于你选哪种工作区。

### 2.6 环境说明得自己拼进去

`await workspace.get_instructions()` 返回一段自动生成的环境说明，约 3000 字符，开头是：

```text
<workspace>You have access to a local workspace at C:\...\code\ch05\sandbox with the following structure:
```

它把**绝对路径**写进去了，为的是让模型知道自己站在哪；后面还列了 `data/`、`skills/` 这些目录各自的用途。

**`Agent` 不会自己去读这段说明**，必须手动拼进 `system_prompt`：

```python
system_prompt=(
    "你叫 Buddy，是一个文件管理助手。"
    "所有文件操作都必须在当前工作区内完成，不要访问工作区以外的路径。"
    "\n\n" + instructions
)
```

漏了这一步，模型不知道工作区有这些目录约定，会在根目录下乱建文件。提示词不是越长越好，但环境说明不能少——模型不会自动看见你的文件系统，你告诉它什么，它就只知道什么。

### 2.7 生命周期：进的时候建目录，出的时候只关连接

```python
async with LocalWorkspace(workdir="./sandbox") as workspace:
    ...
```

- **进入**时把 `skills/` 建出来（里面带一个 `.seed`），`data/` 和 `sessions/` 这时还没有；
- **退出**时调 `close()`，只关掉有状态的 MCP 连接、把 `is_alive` 置成 `False`，`workdir` 里的文件**留在原地**；
- 真正会删文件的是另一个方法 `reset()`，它清掉 `skills/`、`sessions/`、`data/` 和 `.mcp`。

换沙箱后端，`close()` 要做的就多了：断开网关、停掉并移除容器。本地工作区这么轻，是因为它根本没有容器可收。

### 2.8 `offloader`：上下文装不下时的出口

```python
offloader=workspace,   # 上下文装不下时，原文卸载到这里
```

被挤出上下文的原文落到工作区的 `data/` 里，需要时再翻。这一行现在看不出效果，等对话长到要卸载时才显出来。

### 2.9 权限系统认的"工作目录"不等于 `workdir`

这一条最容易混。权限系统确实认"工作目录"，但那指的是**进程当前目录**加上 `working_directories` 里登记过的路径，不是 `LocalWorkspace` 的 `workdir`。

`workdir` 恰好落在进程目录下面时，两者看起来一样；一旦把它挪到别处，权限系统不会跟着搬。

`DEFAULT` 模式下这一层也不看边界，写操作不分内外都要问你；只有 `ACCEPT_EDITS` 会区别对待：目录内的写直接放行，目录外的照问。

一层定起点，一层定要不要问你一声。两层都拦不住越界的路径，笼子不在这儿。

本章代码还顺手把模式设成了 `BYPASS`：

```python
agent.state.permission_context.mode = PermissionMode.BYPASS
```

命令行脚本没有确认界面，不设这一句，第一次写文件就会停在"等人点头"上。第 7 章会把这件事重新管起来。

### 2.10 "先读后写"比提示词可靠

课程小结里那句"把约束写进工具行为，比写在提示词里可靠"，在工作区这一层体现得很具体：路径归一化、只读判断、权限询问，都是代码在跑，不靠模型自觉。

提示词能管住"想不想"，管不住"能不能"。

## 3. 实操环境

* 操作系统：Windows（PowerShell）
* Python：`C:\Users\<your-username>\.venv\Scripts\python.exe`（uv 创建，CPython 3.13.7）
* AgentScope：2.0.13
* 模型服务：DeepSeek OpenAI 兼容接口
* 模型名称：deepseek-chat
* 课程代码目录：`C:\Users\<your-username>\mini-workbuddy\code\ch05`
* 工作区目录：`code\ch05\sandbox`（`workdir` 写的是相对路径 `./sandbox`，以当前目录为基准）

第 5 章没有新增依赖，继续复用第 1 章的虚拟环境和 `.env`。

## 4. 实操步骤

### 4.1 记录运行前的沙箱状态

```powershell
cd 'C:\Users\<your-username>\mini-workbuddy\code\ch05'
Get-ChildItem -LiteralPath .\sandbox -Recurse -File | Select-Object Name, Length, LastWriteTime
```

官方仓库里本来就带了一份 `summary.md`（课程作者跑出来的样例）。先记下它的字节数和修改时间，后面才能证明文件确实被这次运行改写过。

### 4.2 运行 `main.py`

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

### 4.3 运行后核对文件

```powershell
Get-ChildItem -LiteralPath .\sandbox -Recurse -File | Select-Object Name, Length, LastWriteTime
Get-Content -LiteralPath .\sandbox\summary.md -Encoding UTF8
```

`-Encoding UTF8` 不能省，原因见 6.4。

## 5. 运行结果总结

1. 工作区提供了六个工具：`['PowerShell', 'Edit', 'Glob', 'Grep', 'Read', 'Write']`，与课程页标注的 Windows 版本一致。
2. 环境说明共 2941 字符（课程示例 2955），开头是 `<workspace>You have access to a local workspace at C:\...\code\ch05\sandbox`，绝对路径确实写进去了。
3. Buddy 读到了 `README.md`、`todo.txt`，把 README 归纳成三行写进 `summary.md`，并回了一段结构化的"文件清单 + 三行摘要 + 两点补充说明"。
4. 目录树里多出 `skills/` 和它下面的 `.seed`，是进入工作区时自动建的；退出 `async with` 之后仍在，说明 `close()` 不删文件。
5. `summary.md` 从 162 字节变成 159 字节，修改时间 `17:15:23`，是在一次模型调用之后落盘的。

## 6. 实际操作中的发现与问题总结

### 6.1 时间戳只能算半个证据

运行后 `README.md`、`todo.txt` 的修改时间都变成了 `17:15:18`，看起来像"模型改了一大片"。但它们字节数没变（183、66），因为脚本里 `prepare_files()` 每次启动都用 Python 重写了一遍这两份材料——**时间戳变化不等于模型动手**。

真正属于模型的只有 `summary.md`：`17:15:23`，比 README 晚 5 秒，正好是一次模型调用之后。

看证据得先分清"谁写的"：脚本自己写的、工作区初始化建的、模型写的是三件事情。

### 6.2 `162 → 159` 不是内容变了，是换行符变了

少的那 3 个字节，正好是三行各少一个 `\r`：课程作者那份是 Windows 换行 CRLF，模型写出来的是 LF。

文件内容是：

```text
这是一个用于演示工作区的示例项目。
项目包含采集、清洗、导出三个模块。
采集模块已完成，清洗模块仍在开发中。
```

和旧样例**逐字相同**。也就是说，这次运行在内容上什么都没改，只是把换行符统一了。

### 6.3 模型自编了一个"前后对比"

Buddy 的回答里有一段：

> 原有的 `summary.md` 内容与新结果基本一致，本次是覆盖写入，仅做了措辞微调（如「它包含三个模块：采集、清洗、导出」→「项目包含采集、清洗、导出三个模块」），没有丢失信息。

这段话是错的。「它包含三个模块：采集、清洗、导出」是 **`README.md` 的原句**，不是旧 `summary.md` 的内容；旧 summary 本来就是「项目包含采集、清洗、导出三个模块」。它把源材料的句子当成了目标文件的旧内容，编了一个 before → after 的对照。

这比第 3 章那个"标点符号 2 个"更值得警惕：那次是补数字，这次是**伪造对照证据**，形式上完全像"我比对过了"。结论还是老一条——模型说它做了什么，只能当线索，不能当证据。

### 6.4 `Get-Content` 乱码是解码方式错了，不是文件坏了

第一次直接 `Get-Content .\sandbox\summary.md`，屏幕上是一串「杩欐槸涓€涓敤浜庢紨绀哄伐浣滃尯…」这样的乱码。

按两种编码各读一遍就清楚了：文件头三个字节是 `E8 BF 99`，那是「这」的 UTF-8 编码；用 GBK 去解同一个文件，才得到那串乱码。

文件是好的，读法错了。加 `-Encoding UTF8` 之后三行中文正常显示。

这条在 Windows 上很常见：**看到乱码先怀疑解码方式，别急着怀疑文件写坏了**——后者会让你去重跑一遍本来没问题的东西。

### 6.5 这次它没读 `todo.txt`，但把内容列了出来

回答里的文件清单写了 `todo.txt | 待办清单：完成清洗模块、补充单元测试、写导出文档`。这三条内容确实在 `todo.txt` 里，说明它读过；但这个过程没有任何回放，只能事后对着文件核对，不能从回答本身判断它是"读来的"还是"猜到的"。

第 6 章的 `print_trace` 就是为这件事准备的：把 `agent.state.context` 摊开，`->` 和 `<-` 一对一对摆出来。

### 6.6 回答比课程示例长得多

课程示例里 Buddy 只说了一句"读过 README.md 了，三行总结已写进 summary.md"。这次它输出了表格、编号列表和一段自责式补充说明。

不算错，但暴露一个事：提示词里没限制回答长度，模型会把"汇报过程"和"交付结果"两者混在一起。真做产品时，这类过程信息应该放到事件流里用于界面渲染，不该塞进对话正文里面。

## 7. 验收自检

* [x] 能说明 `safe_path` 留下的两个 bug 分别是什么，以及为什么它们不是改代码能解决的；
* [x] 能说出工作区提供的四样东西，以及各自落在哪里；
* [x] 能解释"锚点"和"笼子"的区别，并举出 `LocalWorkspace` 管不住的两个例子；
* [x] 能说出 Windows 和 macOS/Linux 上工作区给的 shell 工具分别叫什么；
* [x] 能解释环境说明为什么必须手动拼进 `system_prompt`；
* [x] 能区分 `close()` 和 `reset()`；
* [x] 能说明权限系统认的"工作目录"和 `workdir` 不是同一个东西；
* [x] 能解释本章代码为什么要设 `PermissionMode.BYPASS`；
* [x] 能说出 `offloader` 在这一章看不出效果的原因；
* [x] 三个脚本之外的核对命令（运行前后对比、按 UTF-8 读文件）都实际跑过。

## 8. 学习心得

本章的收获集中在两个不同点上。一是"工作区"这个词听起来像隔离，实际只是锚点：`list_tools()` 一下就把工具全给齐了，写起来省事，但它拦不住绝对路径，也拦不住 `cd /`。二是看起来最硬的证据（文件修改时间），反而最容易误读：`README.md` 的时间变了却不是模型改的，`summary.md` 的字节数变了却不是内容变了，只有用"谁写的"去拆解问题，时间戳才能说明。

最后一点是我发现，模型说"仅做了措辞微调"那句，其实是它在编造答案，这也算我们常说的“幻觉”。这也让我意识到，它是没读到旧文件，所以才顺着常识编了个对比，而编出来的东西看起来比真的还像真的。

## 9. 参考资料

1. [mini-workbuddy 在线课程](https://datawhalechina.github.io/mini-workbuddy/)

2. [官方 GitHub 仓库](https://github.com/datawhalechina/mini-workbuddy)

3. [第 5 章：装进一个工作区](https://datawhalechina.github.io/mini-workbuddy/05-%E8%A3%85%E8%BF%9B%E4%B8%80%E4%B8%AA%E5%B7%A5%E4%BD%9C%E5%8C%BA.html)

4. [AgentScope 2.0 文档](https://docs.agentscope.io/zh/versions/2.0.11)

5. [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)
