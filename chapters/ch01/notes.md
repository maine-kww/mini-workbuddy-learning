# 第 1 章学习笔记：我们究竟要造什么

## 1. 本章目标

理解 mini-workbuddy 要做的是什么，并完成第一次 Agent 对话运行。

本章核心公式：

> Agent = 模型 + 循环 + 工具

第 1 章只实现了模型接入和基础对话循环，还没有接入文件读写、命令执行等工具。

## 2. 核心概念

### 2.1 模型

模型负责根据输入文本预测下一段文本。它本身没有持久的记忆，也不能直接操作本地文件或执行命令。

### 2.2 循环

循环是 Agent 的骨架。Agent 会按照“观察 → 思考 → 行动 → 再观察”的方式推进任务。第 1 章没有工具，因此内部循环主要表现为一次模型调用和最终回复的形式。

### 2.3 工具

工具是 Agent 的“手和脚”，例如读文件、执行命令、查询数据库。第 1 章尚未注册工具，因此 Agent 不能真正执行这些动作。

## 3. 实操环境

- 操作系统：Windows PowerShell
- Python：uv 创建虚拟环境时使用 CPython 3.13.7（这个环境是我自己安装Python环境版本哦，不是固定的）
- AgentScope：2.0.13
- 模型服务：DeepSeek OpenAI 兼容接口
- 模型名称：deepseek-chat
- 官方课程仓库提交号：248f977

## 4. 环境搭建过程

### 4.1 创建虚拟环境并安装依赖

```powershell
uv venv .venv
uv pip install --python .\.venv\Scripts\python.exe "agentscope>=2.0,<3" python-dotenv
.\.venv\Scripts\python.exe -c "import agentscope; print(agentscope.__version__)"
```

实际验证版本：

```text
2.0.13
```

### 4.2 克隆课程仓库

```powershell
git clone https://github.com/datawhalechina/mini-workbuddy.git
cd .\mini-workbuddy
git log -1 --oneline
```

实际最新提交：

```text
248f977 (HEAD -> main, origin/main, origin/HEAD) 优化8 9 10章的内容表述
```

### 4.3 配置 .env

复制模板：

```powershell
Copy-Item .\code\.env.example .\code\.env
notepad .\code\.env
```

本地配置结构如下，（我的密钥就不写入仓库了，自己的API需要去生成再粘贴哦，到时候在“...KEY=”后面替换就行）：

```ini
OPENAI_API_KEY=sk-***（已填写，不提交）
OPENAI_BASE_URL=https://api.deepseek.com/v1
OPENAI_MODEL=deepseek-chat
```

使用以下命令确认 `.env` 已被 Git 忽略：

```powershell
git status
git check-ignore .\code\.env
```

这里`git status` 显示 working tree clean，`git check-ignore` 输出 `code/.env`，说明密钥文件不会被提交。

## 5. 运行程序

接下来进入第 1 章目录：

```powershell
cd .\code\ch01
```

使用虚拟环境 Python 启动：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

启动成功的标志：

```text
Buddy 已就位（第 1 章版本，还没有工具，只能聊天。输入 /exit 退出）
>
```

## 6. 运行结果

本次测试包括：

1. 询问 Agent 身份；
2. 询问它能做什么；
3. 询问天气，验证它没有实时工具；
4. 告诉它“我叫学习者”；
5. 再次询问名字，验证同进程短期记忆；
6. 输入 `/exit` 正常退出。

完整脱敏运行记录见 [run-log.md](./run-log.md)，实际回执与批改记录见 [receipt.md](./receipt.md)。

## 7. 在第一章中实际踩坑与发现问题的总结

### 7.1 终端当前目录和预期不一致

第一次执行 `uv venv .venv` 和 `git clone` 时，终端位于用户主目录 `C:\Users\<your-username>`，因此产物分别落在：

```text
C:\Users\<your-username>\.venv
C:\Users\<your-username>\mini-workbuddy
```

而不是最初计划的项目总目录里面。

**原因：** PowerShell 中的相对路径都相对于当前终端所在目录。如果没有先执行 `cd`，后续命令默认就在当前目录下运行。

**处理方式：** 本次没有移动文件，而是直接复用现有路径：

- 课程仓库：`C:\Users\<your-username>\mini-workbuddy`
- 虚拟环境：`C:\Users\<your-username>\.venv`
- 运行 Python 时使用虚拟环境绝对路径。

**后续需要注意：** 每章开始前先看终端提示符，确认当前目录是否正确，再执行命令。

### 7.2 虚拟环境不在课程仓库内

我发现虚拟环境创建在用户主目录，而不是课程仓库目录里面：

```text
C:\Users\<your-username>\.venv
```

**原因：** 创建虚拟环境时终端位于用户主目录，导致 `uv venv .venv` 会在当前目录创建 `.venv`，因此虚拟环境没有建在课程仓库目录内。

**处理方式：** 第 1 章没有重新安装，而是通过绝对路径调用虚拟环境：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

该方式可以正常使用 AgentScope 2.0.13。

### 7.3 命令执行后没有看到输出

环境读取检查命令第一次只贴出了命令，没有贴出输出，也没有新的 `PS>` 提示符。

**可能的原因如下：**

- 命令还没有按回车执行；
- PowerShell 正在等待输入；
- 引号没有闭合，终端出现 `>>` 续行提示；
- 输出没有被复制到回执中。

**处理方式：** 在同一台机器上复现该命令（重新打开PowerShell，复制上述命令），确认 `.env` 可以被正常读取：

```text
BASE_URL= https://api.deepseek.com/v1
MODEL= deepseek-chat
KEY_LEN= 35
KEY_PREFIX= sk-
```

后续如果命令没有输出，先不要重复安装，应先判断终端最后一行是否回到 `PS>`、仍在运行、出现 `>>`，还是出现红色报错。

### 7.4 `.env.example` 的斜杠说明存在轻微不一致

官方 `.env.example` 注释建议末尾不要加斜杠，但我的示例值写成了：

```ini
OPENAI_BASE_URL=https://api.deepseek.com/
```

解决方式：本次统一使用更明确的地址：

```ini
OPENAI_BASE_URL=https://api.deepseek.com/v1
```

如果后续出现 `404 Not Found`，应优先检查 `/v1` 是否缺失、多余或与服务商端点不匹配的问题。

### 7.5 `git status` 显示 clean，但 `.env` 实际存在

执行 `git status` 时输出：

```text
nothing to commit, working tree clean
```

但 `code/.env` 文件确实已经创建。

**原因：** `.env` 是密钥文件，官方 `.gitignore` 已配置 `code/.env`，因此 Git 会忽略它，`git status` 不会显示。

**验证方式：**

```powershell
git check-ignore .\code\.env
```

输出：

```text
".\\code\\.env"
```

这表示该文件已被忽略，不会被提交。

### 7.6 模型回答“能跑命令”，但第 1 章并没有工具

程序回答：

```text
我能帮你跑命令、查文件、写脚本、调试代码——命令行里的事基本都能搭把手。
```

但第 1 章代码没有注册任何 Tool。

**原因：** 这是模型根据系统提示生成的自然语言回答，不代表 Agent 已经具备真实工具能力。第 1 章只完成了模型接入和对话循环的功能。

**我的理解：**

- 第 1 章：能聊天、有短期记忆；
- 第 3 章：开始接入工具；
- 第 5 章：才能在工作区里读写文件；
- 第 7 章：才会加入危险操作确认和权限控制。

模型说“我能做”但不等于代码里已经实现能做的环境（或者叫能力更合适）。

### 7.7 系统 Python 与 uv 虚拟环境 Python 版本显示不同

环境预检时系统 `python --version` 显示 Python 3.13.16；创建虚拟环境时 uv 显示 `Using CPython 3.13.7`。

**原因：** 系统 `python` 命令和 uv 创建虚拟环境时选用的 Python 解释器可能不是同一个。虚拟环境会使用自己的 Python，不影响课程运行。

**处理方式：** 运行课程时优先使用虚拟环境中的解释器：

```powershell
C:\Users\<your-username>\.venv\Scripts\python.exe
```

而不是直接使用系统 `python`。

## 8. 验收自检

- [x] AgentScope 版本为 2.x；
- [x] `.env` 已创建并被 Git 忽略；
- [x] `main.py` 可以正常启动；
- [x] 可以完成多轮对话；
- [x] 同进程内记忆测试通过；
- [x] `/exit` 可以正常退出；
- [x] 能说明第 1 章尚未接入工具。

## 9. 学习心得

第一次跑通第 1 章后，最直观的感受是：Agent 并不是一个神秘的黑盒。它的最小结构确实可以拆成“模型 + 循环 + 工具”。第 1 章虽然还没有工具，但已经能看到模型调用、消息输入、Agent 历史维护和对话循环的基本形态。

另一个重要收获是：模型的自然语言回答不能直接等同于真实能力。它说自己“能跑命令”，可能只是针对这句话的固定回答，所以在没有注册工具之前，它并不能真正执行交付的命令。所以接下来在后续学习第 3 章工具调用时，需要着重点观察工具是如何被注册、参数如何传递、执行结果是如何回到模型的。

## 10. 参考资料

1. [mini-workbuddy 在线课程](https://datawhalechina.github.io/mini-workbuddy/)
2. [官方 GitHub 仓库](https://github.com/datawhalechina/mini-workbuddy)
3. [第 1 章：我们究竟要造什么](https://datawhalechina.github.io/mini-workbuddy/01-%E6%88%91%E4%BB%AC%E7%A9%B6%E7%AB%9F%E8%A6%81%E9%80%A0%E4%BB%80%E4%B9%88.html)
4. [AgentScope 2.0 文档](https://docs.agentscope.io/zh/versions/2.0.11)
5. [DeepSeek API 文档](https://api-docs.deepseek.com/zh-cn/)
