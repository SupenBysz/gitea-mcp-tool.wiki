# 更新日志

## v1.7.0 (2025-11-26)

### 新增功能
- **交互式初始化命令** `keactl init`
  - `keactl init` - 交互式向导，智能选择初始化类型
  - `keactl init global` - 全局环境初始化 (~/.gitea-mcp/config.json)
  - `keactl init project` - 项目级初始化 (.gitea-mcp.json)
- 自动检测 Git remote 提取服务器/所有者/仓库信息
- Token 多来源支持：直接输入、引用全局配置、环境变量
- `--auto` 参数支持非交互模式（CI/脚本使用）

## v1.6.3 (2025-11-25)

### 修复
- 修复 `gitea_project_add_issue` API 路径和参数问题

## v1.6.2 (2025-11-24)

### 新增
- 添加 `gitea_repo_update` 工具用于更新仓库元数据

### 改进
- 扩展项目看板 prompt 展示详细信息

## v1.6.1 (2025-11-23)

### 修复
- 移除 prompt 名称中的重复前缀
- 简化配置，清除环境变量并指定 registry

## v1.6.0 (2025-11-22)

### 新增
- 添加 MCP upgrade 工具支持自动更新
- 完善 Branch 和 Tag 管理工具
- 添加 Commit 和 Contents API 支持

## v1.5.0 (2025-11-20)

### 新增
- 完整的 Actions/Workflow 支持
- SSH Key 和 GPG Key 管理
- 协作者管理功能
- Star 和 Follow 功能

## v1.4.0 (2025-11-18)

### 新增
- Webhook 管理（仓库和组织级别）
- Label 管理（仓库和组织级别）
- Release 管理和附件操作
- Notification 通知管理

## v1.3.0 (2025-11-15)

### 新增
- Team 团队管理
- Wiki 完整支持（CRUD + 搜索 + 历史）
- Project 项目看板管理

## v1.2.0 (2025-11-12)

### 新增
- Milestone 里程碑管理
- Organization 组织管理
- Token 管理

## v1.1.0 (2025-11-10)

### 新增
- Pull Request 完整支持
- Review 代码审查
- keactl CLI 工具

## v1.0.0 (2025-11-08)

### 首次发布
- 基础 Issue 管理
- Repository 仓库操作
- User 用户信息
- Context 上下文管理
- 4 个交互式 Prompts