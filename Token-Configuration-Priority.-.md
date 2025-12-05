# Agent Token 配置优先级规范

本文档详细说明 Gitea MCP Tool 中 Agent Token 的配置优先级和解析机制。

## 配置层级优先级

Token 配置采用多层级架构，优先级从高到低依次为：

```
┌─────────────────────────────────────────────────────────────────┐
│                    Token 配置优先级（从高到低）                    │
├─────────────────────────────────────────────────────────────────┤
│  1. 工具参数级      - 工具调用时直接传入的 Token                  │
│  2. 本地项目级      - .gitea-mcp.local.json（私有，不提交）       │
│  3. 项目级          - .gitea-mcp.json（公共，提交到 Git）         │
│  4. 用户级          - ~/.gitea-mcp/config.json（全局配置）        │
└─────────────────────────────────────────────────────────────────┘
```

## 各层级详细说明

### 1. 工具参数级（最高优先级）

在工具调用时直接传入 Token，具有最高优先级，会覆盖所有其他配置。

**使用场景：**
- 临时使用不同的 Token
- 测试特定权限的 Token
- 跨服务器操作

**示例：**
```typescript
// 工具调用时直接指定 Token（伪代码示意）
gitea_repo_get({
  owner: "Kysion",
  repo: "my-project",
  _token: "your_override_token"  // 工具参数级 Token
})
```

### 2. 本地项目级（.gitea-mcp.local.json）

存放于项目根目录，用于存储敏感信息，**必须加入 .gitignore**。

**文件路径：** `<project-root>/.gitea-mcp.local.json`

**配置示例：**
```json
{
  "gitea": {
    "apiToken": "your_secret_token_here",
    "apiTokenEnv": "MY_GITEA_TOKEN",
    "tokenRef": "token-uuid-from-global-config"
  },
  "overrides": {
    "owner": "OverrideOwner",
    "repo": "override-repo"
  }
}
```

**Token 解析顺序（本层级内）：**
1. `gitea.apiToken` - 直接存储的 Token 值
2. `gitea.apiTokenEnv` - 引用的环境变量名
3. `gitea.tokenRef` - 引用全局配置中的 Token ID

### 3. 项目级（.gitea-mcp.json）

存放于项目根目录，用于存储可公开的项目配置，**提交到 Git**。

**文件路径：** `<project-root>/.gitea-mcp.json`

**配置示例：**
```json
{
  "version": "1.0",
  "gitea": {
    "url": "https://gitea.example.com",
    "serverRef": "server-uuid",
    "name": "My Gitea Server"
  },
  "project": {
    "owner": "MyOrg",
    "repo": "my-project",
    "org": "MyOrg",
    "projectId": 1
  },
  "defaults": {
    "setAsDefaultContext": true
  }
}
```

> **注意：** 此文件不应包含 Token，Token 应放在 `.local.json` 或通过环境变量配置。

### 4. 用户级（~/.gitea-mcp/config.json）

全局配置文件，用于管理多个 Gitea 服务器和 Token。

**文件路径：** `~/.gitea-mcp/config.json`

**配置示例：**
```json
{
  "version": "1.0",
  "giteaServers": [
    {
      "id": "uuid-1",
      "url": "https://gitea.production.com",
      "name": "Production",
      "isDefault": true,
      "tokens": [
        {
          "id": "token-uuid-1",
          "name": "Main Token",
          "token": "your_production_token",
          "isDefault": true,
          "scopes": ["repo", "user"],
          "createdAt": "2024-01-01T00:00:00Z"
        }
      ]
    },
    {
      "id": "uuid-2",
      "url": "https://gitea.staging.com",
      "name": "Staging",
      "isDefault": false,
      "tokens": [
        {
          "id": "token-uuid-2",
          "name": "Staging Token",
          "token": "your_staging_token",
          "isDefault": true
        }
      ]
    }
  ],
  "settings": {
    "language": "zh",
    "autoSave": true,
    "autoDetectFromGit": true,
    "apiTimeout": 30000,
    "logLevel": "info"
  }
}
```

## Token 解析流程图

```
                    ┌──────────────────┐
                    │   开始解析 Token   │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ 1. 检查工具参数级  │
                    │    是否传入 Token │
                    └────────┬─────────┘
                             │
                     有 Token │ 无 Token
                    ┌────────┴─────────┐
                    ▼                  ▼
              ┌──────────┐    ┌──────────────────┐
              │ 使用该    │    │ 2. 检查本地项目级  │
              │ Token    │    │ .gitea-mcp.local │
              └──────────┘    └────────┬─────────┘
                                       │
                               有配置   │ 无配置
                              ┌────────┴─────────┐
                              ▼                  ▼
                    ┌──────────────────┐  ┌──────────────────┐
                    │ 解析本地项目级    │  │ 3. 检查项目级      │
                    │ Token 配置       │  │ .gitea-mcp.json  │
                    └────────┬─────────┘  └────────┬─────────┘
                             │                     │
                             ▼             有配置   │ 无配置
                    ┌──────────────────┐  ┌────────┴─────────┐
                    │ apiToken 直接值?  │  ▼                  ▼
                    │ apiTokenEnv 环境? │  ┌──────────┐  ┌──────────────────┐
                    │ tokenRef 引用?   │  │ 解析项目级│  │ 4. 检查用户级     │
                    └──────────────────┘  │ Token    │  │ ~/.gitea-mcp/    │
                                          └──────────┘  └────────┬─────────┘
                                                                 │
                                                         有配置   │ 无配置
                                                        ┌────────┴─────────┐
                                                        ▼                  ▼
                                               ┌──────────────┐    ┌──────────┐
                                               │ 使用默认服务器 │    │ 报错：    │
                                               │ 的默认 Token │    │ 未配置    │
                                               └──────────────┘    │ Token    │
                                                                   └──────────┘
```

## 层级内 Token 解析优先级

在本地项目级（`.gitea-mcp.local.json`）内部，Token 的解析也有优先级：

| 优先级 | 字段 | 说明 | 示例 |
|--------|------|------|------|
| 1 (最高) | `gitea.apiToken` | 直接存储 Token 值 | `"apiToken": "gta_xxxxx"` |
| 2 | `gitea.apiTokenEnv` | 引用环境变量名 | `"apiTokenEnv": "MY_TOKEN"` |
| 3 (最低) | `gitea.tokenRef` | 引用全局配置 Token ID | `"tokenRef": "uuid-123"` |

## 环境变量配置

除了配置文件，还支持通过环境变量配置 Token：

| 环境变量 | 说明 | 优先级说明 |
|----------|------|------------|
| `GITEA_API_TOKEN` | API Token | 等同于本地项目级 |
| `GITEA_TOKEN` | API Token（别名） | 等同于本地项目级 |

**环境变量在 MCP 客户端配置中设置：**
```json
{
  "mcpServers": {
    "gitea-mcp-tool": {
      "command": "gitea-mcp",
      "env": {
        "GITEA_BASE_URL": "https://gitea.example.com",
        "GITEA_API_TOKEN": "your_token_here"
      }
    }
  }
}
```

## 完整优先级总览

| 优先级 | 来源 | 说明 |
|--------|------|------|
| 1 (最高) | 工具参数直接传入 | 临时覆盖，最高优先级 |
| 2 | 环境变量 `GITEA_API_TOKEN` | MCP 客户端配置的环境变量 |
| 3 | `.gitea-mcp.local.json` → `apiToken` | 本地项目级直接值 |
| 4 | `.gitea-mcp.local.json` → `apiTokenEnv` | 本地项目级环境变量引用 |
| 5 | `.gitea-mcp.local.json` → `tokenRef` | 本地项目级全局 Token 引用 |
| 6 | `.gitea-mcp.json` → `tokenRef` | 项目级全局 Token 引用 |
| 7 (最低) | `~/.gitea-mcp/config.json` 默认 Token | 用户级默认服务器默认 Token |

## 最佳实践

### 推荐的 Token 配置方式

1. **开发环境**：使用 `.gitea-mcp.local.json` 的 `apiToken` 或 `tokenRef`
2. **CI/CD 环境**：使用环境变量 `GITEA_API_TOKEN`
3. **多服务器场景**：使用全局配置 + `tokenRef` 引用

### 安全建议

1. **永远不要** 将 Token 提交到 Git
2. 确保 `.gitea-mcp.local.json` 在 `.gitignore` 中
3. 使用最小权限原则配置 Token scope
4. 定期轮换 Token

### .gitignore 配置

```gitignore
# Gitea MCP 本地配置（包含敏感信息）
.gitea-mcp.local.json
```

## 相关文档

- [Configuration](Configuration) - 完整配置说明
- [Tools](Tools) - 工具列表
- [Installation](Installation) - 安装指南