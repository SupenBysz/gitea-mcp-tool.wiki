# Prompts 使用指南

Gitea MCP Tool 提供 4 个交互式 Prompts（提示模板），帮助用户通过引导式对话完成常见操作。

## 什么是 Prompts？

Prompts 是 MCP 协议中的交互式模板功能，允许 AI 助手通过结构化的对话流程引导用户完成复杂操作。与直接调用工具不同，Prompts 会：

1. 询问必要信息
2. 验证输入
3. 提供上下文帮助
4. 执行相关操作

## 可用的 Prompts

### 1. 配置连接 (gitea-mcp-tool:配置连接)

用于初始化 Gitea MCP 配置，设置仓库上下文。

**使用场景**：
- 首次使用 MCP Tool
- 切换到新仓库
- 重新配置连接

**引导流程**：
1. 检测 Git 仓库信息
2. 确认或输入 owner/repo
3. 设置默认上下文
4. 创建配置文件

**示例对话**：
```
用户: 使用配置连接 prompt
AI: 我检测到当前目录是一个 Git 仓库：
    - Owner: your-org
    - Repo: my-project
    - Server: https://your-gitea-server.com

    是否使用这些信息配置连接？
```

### 2. 创建 Issue (gitea-mcp-tool:创建Issue)

引导用户创建新的 Issue。

**使用场景**：
- 报告 Bug
- 提出功能请求
- 创建任务

**引导流程**：
1. 输入 Issue 标题
2. 描述详细内容
3. 选择标签（可选）
4. 指派负责人（可选）
5. 关联里程碑（可选）
6. 确认并创建

**示例对话**：
```
用户: 创建一个新 Issue
AI: 好的，我来帮你创建 Issue。

    请输入 Issue 标题：
用户: 登录页面样式错乱
AI: 请描述问题详情（支持 Markdown）：
用户: 在移动端访问时，登录按钮位置偏移...
AI: 是否需要添加标签？当前仓库有以下标签：
    - bug
    - enhancement
    - documentation
用户: bug
AI: Issue 已创建！
    #42: 登录页面样式错乱
    https://your-gitea-server.com/your-org/my-project/issues/42
```

### 3. 创建 PR (gitea-mcp-tool:创建PR)

引导用户创建 Pull Request。

**使用场景**：
- 提交功能分支
- 代码审查请求
- 合并代码变更

**引导流程**：
1. 选择源分支（head）
2. 选择目标分支（base）
3. 输入 PR 标题
4. 添加描述
5. 选择审查者（可选）
6. 确认并创建

**示例对话**：
```
用户: 创建 PR
AI: 好的，我来帮你创建 Pull Request。

    请选择源分支（你的功能分支）：
    - feature/login-ui
    - feature/dashboard
    - fix/button-style
用户: feature/login-ui
AI: 请选择目标分支：
    - main
    - develop
用户: develop
AI: 请输入 PR 标题：
用户: feat: 优化登录页面 UI
AI: Pull Request 已创建！
    #15: feat: 优化登录页面 UI
    https://your-gitea-server.com/your-org/my-project/pulls/15
```

### 4. 初始化项目看板 (gitea-mcp-tool:初始化项目看板)

引导用户创建和配置项目看板。

**使用场景**：
- 新项目启动
- 任务管理设置
- 敏捷开发看板

**引导流程**：
1. 输入项目名称
2. 添加项目描述
3. 创建默认列（To Do, In Progress, Done）
4. 可选：添加自定义列
5. 确认并创建

**示例对话**：
```
用户: 初始化项目看板
AI: 好的，我来帮你创建项目看板。

    请输入项目名称：
用户: Sprint 2024-Q1
AI: 请输入项目描述（可选）：
用户: 2024年第一季度开发计划
AI: 是否创建默认列？
    - To Do（待处理）
    - In Progress（进行中）
    - Done（已完成）
用户: 是
AI: 项目看板已创建！
    Sprint 2024-Q1
    - 已创建 3 个列
    https://your-gitea-server.com/your-org/my-project/projects/1
```

## 如何使用 Prompts

### 在 Claude Desktop 中

1. 点击对话框中的 "+" 按钮
2. 选择 "Use a prompt"
3. 找到 `gitea-mcp-tool` 下的 Prompts
4. 点击选择要使用的 Prompt

### 在 Claude CLI 中

直接在对话中提及 Prompt 名称：
```
使用 gitea-mcp-tool:创建Issue prompt
```

### 在其他 MCP 客户端中

不同客户端的 Prompt 调用方式可能有所不同，请参考各客户端文档。

## Prompts vs 直接调用工具

| 特性 | Prompts | 直接调用工具 |
|------|---------|-------------|
| 交互方式 | 引导式对话 | 单次调用 |
| 适合场景 | 新手用户、复杂操作 | 熟悉用户、自动化脚本 |
| 参数输入 | 逐步引导 | 一次性提供所有参数 |
| 错误处理 | 可以回退修改 | 需要重新调用 |

## 注意事项

1. **上下文设置**：使用 Prompts 前建议先设置上下文（`gitea_context_set`），这样可以省略重复输入 owner/repo
2. **客户端支持**：不是所有 MCP 客户端都支持 Prompts 功能，请确认您的客户端版本
3. **权限要求**：Prompts 执行的操作需要对应的 API Token 权限
