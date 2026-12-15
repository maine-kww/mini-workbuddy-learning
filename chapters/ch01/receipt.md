# 第 1 章实操回执与批改记录

本文件记录第 1 章 “操作任务单 → 实际执行回执 → 批改结论” 的完整过程。所有终端输出均已脱敏，API Key 不写入仓库。

## 一、操作任务单

### 任务 1：检查基础环境



```
python --version
git --version
uv --version
node --version
```

**命令含义：**



| 命令                 | 含义                       |
| ------------------ | ------------------------ |
| `python --version` | 查看系统 Python 版本           |
| `git --version`    | 查看 Git 版本                |
| `uv --version`     | 查看 uv 版本                 |
| `node --version`   | 查看 Node.js 版本，后续前端章节可能使用 |

### 任务 2：创建虚拟环境并安装 AgentScope



```
uv venv .venv
uv pip install --python .\.venv\Scripts\python.exe "agentscope>=2.0,<3" python-dotenv
.\.venv\Scripts\python.exe -c "import agentscope; print(agentscope.__version__)"
```

**命令含义：**



| 命令片段                                  | 含义                              |
| ------------------------------------- | ------------------------------- |
| `uv venv .venv`                       | 在当前目录创建名为 `.venv` 的 Python 虚拟环境 |
| `uv pip install`                      | 使用 uv 安装 Python 包               |
| `--python .\.venv\Scripts\python.exe` | 指定安装到当前虚拟环境，避免污染系统 Python       |
| `"agentscope>=2.0,<3"`                | 安装 AgentScope 2.x，不安装 3.x       |
| `python-dotenv`                       | 读取 `.env` 配置文件                  |
| `import agentscope`                   | 验证 AgentScope 可以被导入             |

### 任务 3：克隆官方课程仓库



```
git clone https://github.com/datawhalechina/mini-workbuddy.git
cd .\mini-workbuddy
git log -1 --oneline
```

**命令含义：**



| 命令片段                   | 含义                |
| ---------------------- | ----------------- |
| `git clone`            | 从 GitHub 下载完整课程仓库 |
| `cd .\mini-workbuddy`  | 进入刚下载的课程仓库目录      |
| `git log -1 --oneline` | 查看最近一次提交，确认仓库下载完整 |

### 任务 4：创建并填写 `.env`



```
Copy-Item .\code\.env.example .\code\.env
notepad .\code\.env
```

**命令含义：**



| 命令片段                  | 含义                 |
| --------------------- | ------------------ |
| `Copy-Item`           | 复制官方配置模板           |
| `.\code\.env.example` | 官方提供的配置模板          |
| `.\code\.env`         | 本地实际使用的私密配置文件      |
| `notepad`             | 用记事本打开 `.env` 进行编辑 |

配置结构：



```
OPENAI_API_KEY=sk-你的真实key
OPENAI_BASE_URL=https://api.deepseek.com/v1
OPENAI_MODEL=deepseek-chat
```

### 任务 5：确认 `.env` 被 Git 忽略



```
git status
git check-ignore .\code\.env
```

**命令含义：**



| 命令片段                           | 含义                            |
| ------------------------------ | ----------------------------- |
| `git status`                   | 查看当前 Git 工作区状态                |
| `git check-ignore .\code\.env` | 检查 `.env` 是否被 `.gitignore` 忽略 |

### 任务 6：运行第 1 章程序



```
cd .\code\ch01
C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
```

**命令含义：**



| 命令片段                                                | 含义                            |
| --------------------------------------------------- | ----------------------------- |
| `cd .\code\ch01`                                    | 进入第 1 章代码目录                   |
| `C:\Users\<your-username>\.venv\Scripts\python.exe` | 使用已安装 AgentScope 的虚拟环境 Python |
| `.\main.py`                                         | 运行第 1 章程序                     |

启动后依次测试：



```
你是谁？
你能做什么？
今天天气怎样？
我叫学习者
我刚才告诉你我叫什么？
/exit
```

## 二、实际执行回执

### 回执 1：虚拟环境与依赖安装



```
PS C:\Users\<your-username>> uv venv .venv
Using CPython 3.13.7
Creating virtual environment at: .venv
Activate with: .venv\Scripts\activate

PS C:\Users\<your-username>> uv pip install --python .\.venv\Scripts\python.exe "agentscope>=2.0,<3" python-dotenv
Resolved 97 packages in 3.15s
Prepared 80 packages in 1m 13s
Installed 97 packages in 2.77s
 + agentscope==2.0.13
 + python-dotenv==1.2.4

PS C:\Users\<your-username>> .\.venv\Scripts\python.exe -c "import agentscope; print(agentscope.__version__)"
2.0.13
```

**批改：通过。** AgentScope 主版本为 2.0.13，符合课程要求。

### 回执 2：克隆课程仓库



```
PS C:\Users\<your-username>> git clone https://github.com/datawhalechina/mini-workbuddy.git
Cloning into 'mini-workbuddy'...
remote: Enumerating objects: 796, done.
remote: Counting objects: 100% (473/473), done.
remote: Compressing objects: 100% (295/295), done.
remote: Total 796 (delta 294), reused 304 (delta 166), pack-reused 323 (from 1)
Receiving objects: 100% (796/796), 8.97 MiB | 1.06 MiB/s, done.
Resolving deltas: 100% (390/390), done.

PS C:\Users\<your-username>> cd .\mini-workbuddy
PS C:\Users\<your-username>\mini-workbuddy> git log -1 --oneline
248f977 (HEAD -> main, origin/main, origin/HEAD) 优化8 9 10章的内容表述
```

**批改：通过。** 仓库克隆完整，本地 `main` 分支与远程 `origin/main` 一致。

### 回执 3：`.env` 忽略检查



```
PS C:\Users\<your-username>\mini-workbuddy> git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

PS C:\Users\<your-username>\mini-workbuddy> git check-ignore .\code\.env
".\\code\\.env"
```

**批改：通过。** `code/.env` 已被 Git 忽略，密钥不会进入提交。

脱敏检查确认：



```
OPENAI_API_KEY=<已填写，前缀 sk-***>
OPENAI_BASE_URL=https://api.deepseek.com/v1
OPENAI_MODEL=deepseek-chat
```

### 回执 4：环境读取检查

第一次执行环境读取命令时，终端只贴出了命令，没有输出。随后在同一台机器上复现该命令，确认配置可被读取：



```
BASE_URL= https://api.deepseek.com/v1
MODEL= deepseek-chat
KEY_LEN= 35
KEY_PREFIX= sk-
```

**批改：通过。** `.env` 中的接口地址、模型名和 Key 均可被 Python 读取。

### 回执 5：第 1 章程序运行



```
PS C:\Users\<your-username>\mini-workbuddy\code\ch01> C:\Users\<your-username>\.venv\Scripts\python.exe .\main.py
Buddy 已就位（第 1 章版本，还没有工具，只能聊天。输入 /exit 退出）
> 你是谁？
我是 Buddy，你的命令行工作助手。有什么需要帮忙的？
> 你能做什么？
我能帮你跑命令、查文件、写脚本、调试代码——命令行里的事基本都能搭把手。
> 今天天气怎样？
我没法查天气，也没有联网。你可以试试 `curl wttr.in` 看看。
> 我叫学习者
好的，学习者，记住了。接下来想让我帮你做点什么？
> 我刚才告诉你我叫什么？
你叫学习者。
> /exit
（已退出）
PS C:\Users\<your-username>\mini-workbuddy\code\ch01>
```

**批改：通过。** 程序正常启动、多轮对话正常、同进程记忆测试通过、`/exit` 正常退出。

## 三、批改结论



* AgentScope 2.0.13 安装成功；

* 官方课程仓库克隆完整；

* `.env` 已正确配置并被 Git 忽略；

* `main.py` 可以正常启动；

* 多轮对话和同进程记忆测试通过；

* `/exit` 可以正常退出；

* 第 1 章未接入工具，模型回答 “能跑命令” 不代表真实工具能力；

* 我在实操中出现的主要问题是终端当前目录与预期不一致，以及虚拟环境创建在用户主目录；本次通过绝对路径复用环境，不影响运行。

