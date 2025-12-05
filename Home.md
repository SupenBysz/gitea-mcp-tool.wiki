# Gitea MCP Tool

Gitea API 的 MCP (Model Context Protocol) 服务器，让 AI 助手能够与 Gitea 进行交互。

## 快速导航

- [安装指南](Installation) - 安装和升级说明
- [配置说明](Configuration) - 客户端配置和环境变量
- [工具列表](Tools) - 199 个可用工具的完整列表
- [Prompts 使用](Prompts) - 4 个交互式引导模板
- [CLI 指南](CLI) - keactl 命令行工具
- [API 参考](APIReference) - API 使用示例
- [更新日志](Changelog) - 版本更新历史

## 特性

- **199 个工具** - 覆盖 99% Gitea API
- **4 个交互式 Prompts** - 引导式操作模板
- **多客户端支持** - Claude Desktop、Claude CLI、Cline、Cursor、Windsurf
- **CLI 工具** - `keactl` 命令行工具

## 快速开始

```bash
# 安装
npm install -g gitea-mcp-tool

# 配置后使用
gitea_context_set({ owner: "your-org", repo: "your-repo" })
gitea_issue_list({ state: "open" })
```

## 版本信息

**当前版本**: v1.6.3 | **工具数**: 199 | **API 覆盖**: 99%

## 问题反馈

如有问题，请 [提交 Issue](https://gitea.ktyun.cc/Kysion/entai-gitea-mcp/issues)