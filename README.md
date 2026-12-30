# Mini Workbuddy 学习记录

本仓库用于记录我学习 Datawhale《mini-workbuddy：用 AgentScope 从零搭一个本地智能体工作台》的逐章实操过程，内容包括学习笔记、实操任务单、执行回执、运行记录、踩坑总结和参考资料来源。

## 学习来源

- 课程名称：Datawhale《mini-workbuddy：用 AgentScope 从零搭一个本地智能体工作台》
- 在线阅读：<https://datawhalechina.github.io/mini-workbuddy/>
- 官方仓库：<https://github.com/datawhalechina/mini-workbuddy>
- 课程作者：DatawhaleChina / 牧小熊-项目负责人

## 学习进度

- [x] 第 1 章：我们究竟要造什么
- [x] 第 2 章：读懂一次对话
- [x] 第 3 章：给它一双手
- [x] 第 4 章：解剖 ReAct 循环
- [x] 第 5 章：装进一个工作区
- [x] 第 6 章：工具不够用就自己造
- [x] 第 7 章：别让它乱删东西
- [x] 第 8 章：别乱猜，先问一句
- [x] 第 9 章：会话要活下去
- [x] 第 10 章：后端把事件流出去
- [x] 第 11 章：前端把事件拼成界面
- [x] 第 12 章：交互闭环
- [x] 第 13 章：日志、成本与可观测
- [x] 第 14 章：毕业设计

## 仓库结构

```text
mini-workbuddy-learning/
├── README.md
├── SOURCE.md
└── chapters/
    ├── ch01/
    │   ├── notes.md      # 第 1 章学习笔记与踩坑总结
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   └── run-log.md    # 脱敏后的终端运行记录
    ├── ch02/
    │   ├── notes.md      # 第 2 章学习笔记与概念总结
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 2 章终端运行截图
    ├── ch03/
    │   ├── notes.md      # 第 3 章学习笔记：工具调用机制与 Toolkit
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 3 章终端运行截图
    ├── ch04/
    │   ├── notes.md      # 第 4 章学习笔记：手写循环、七件漏项与事件时间线
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 4 章终端运行截图
    ├── ch05/
    │   ├── notes.md      # 第 5 章学习笔记：工作区、锚点与隔离强度
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 5 章终端运行截图
    ├── ch06/
    │   ├── notes.md      # 第 6 章学习笔记：自定义工具与调用轨迹
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 6 章终端运行截图
    ├── ch07/
    │   ├── notes.md      # 第 7 章学习笔记：五种权限模式与先读后写
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 7 章终端运行截图
    ├── ch08/
    │   ├── notes.md      # 第 8 章学习笔记：结构化方案与两道确认关
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 8 章终端运行截图
    ├── ch09/
    │   ├── notes.md      # 第 9 章学习笔记：AgentState 与三键存储
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 9 章终端运行截图
    ├── ch10/
    │   ├── notes.md      # 第 10 章学习笔记：SSE 帧、心跳与续传
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 10 章终端与验证页截图
    ├── ch11/
    │   ├── notes.md      # 第 11 章学习笔记：手写 SSE 客户端与三栏渲染
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 11 章界面截图
    ├── ch12/
    │   ├── notes.md      # 第 12 章学习笔记：确认、提问与中断
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 12 章界面截图
    ├── ch13/
    │   ├── notes.md      # 第 13 章学习笔记：JSONL 账本与成本核算
    │   ├── receipt.md    # 操作任务单、实际回执与批改记录
    │   ├── run-log.md    # 脱敏后的终端运行记录
    │   └── screenshots/  # 第 13 章用量面板截图
    └── ch14/
        ├── notes.md      # 第 14 章学习笔记：六项自检的断言设计
        ├── receipt.md    # 操作任务单、实际回执与批改记录
        └── run-log.md    # 命令行自检记录
```

## 运行环境

- 操作系统：Windows PowerShell
- Python：uv 创建虚拟环境时使用 CPython 3.13.7（本机实际版本，不是课程固定版本）
- AgentScope：2.0.13
- 模型服务：DeepSeek OpenAI 兼容接口
- 模型名称：deepseek-chat

本仓库中的命令以 Windows PowerShell 为主，同时尽量保持通用。任何支持 OpenAI 兼容接口的模型服务，都可以按照章节中的 `.env` 配置方式继续使用。

## 打卡说明

本仓库保留每章的实操过程证据，包括：

1. 我收到的操作任务单；
2. 实际执行命令和终端输出；
3. 执行后的批改结论；
4. 遇到的问题、原因和解决方式；
5. 学习心得与参考资料来源。

## 许可与来源声明

本仓库为个人学习与实操记录。课程教程正文采用 CC BY-NC-SA 4.0 许可；官方仓库 `code/` 目录下的示例代码按官方 README 说明可自由用于学习与商业项目。

详细参考资料见 [SOURCE.md](./SOURCE.md)。
