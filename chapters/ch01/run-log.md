# 第 1 章运行记录

本文件记录第 1 章脱敏后的终端运行过程。API Key 已隐藏，本地用户名统一替换为 `<your-username>`。

## 1. 环境与依赖安装

### 1.1 创建虚拟环境

```powershell
PS C:\Users\<your-username>> uv venv .venv
Using CPython 3.13.7
Creating virtual environment at: .venv
Activate with: .venv\Scripts\activate
```

### 1.2 安装 AgentScope

```powershell
PS C:\Users\<your-username>> uv pip install --python .\.venv\Scripts\python.exe "agentscope>=2.0,<3" python-dotenv
Resolved 97 packages in 3.15s
Prepared 80 packages in 1m 13s
Installed 97 packages in 2.77s
 + agentscope==2.0.13
 + python-dotenv==1.2.4
```

### 1.3 验证版本

```powershell
PS C:\Users\<your-username>> .\.venv\Scripts\python.exe -c "import agentscope; print(agentscope.__version__)"
2.0.13
```

## 2. 克隆官方课程仓库

```powershell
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

## 3. 配置 `.env` 并确认忽略

### 3.1 复制配置模板

```powershell
Copy-Item .\code\.env.example .\code\.env
notepad .\code\.env
```

### 3.2 Git 状态检查

```powershell
PS C:\Users\<your-username>\mini-workbuddy> git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### 3.3 确认 `.env` 被忽略

```powershell
PS C:\Users\<your-username>\mini-workbuddy> git check-ignore .\code\.env
".\\code\\.env"
```

### 3.4 脱敏配置检查

```text
OPENAI_API_KEY=<已填写，前缀 sk-***>
OPENAI_BASE_URL=https://api.deepseek.com/v1
OPENAI_MODEL=deepseek-chat
```

## 4. 启动第 1 章程序

```powershell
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

## 5. 结果分析

- 程序正常启动并退出；
- 模型接口调用成功；
- 多轮对话正常；
- 同进程记忆测试通过；
- 天气问题无法实时查询，符合第 1 章尚未接入工具的预期；
- `/exit` 可以干净退出，没有残留异常堆栈。

## 6. 截图说明

本次第 1 章学习记录以脱敏后的终端文本为准，不补充运行截图。后续如果需要增加截图，可再放入 `screenshots/` 目录，并在本节插入对应 Markdown 图片引用说明。
