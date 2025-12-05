# 配置说明

本指南介绍 Gitea MCP Tool 的配置系统，包括配置文件位置、优先级和各种配置方式。

## 配置架构概览

Gitea MCP Tool 采用多层配置架构，支持灵活的配置方式：

```
┌─────────────────────────────────────────────────────────────────┐
│                    配置优先级（从高到低）                          │
├─────────────────────────────────────────────────────────────────┤
│  1. 工具参数级      - 工具调用时直接传入                           │
│  2. 本地项目级      - .gitea-mcp.local.json（私有，不提交）        │
│  3. 项目级          - .gitea-mcp.json（公共，提交到 Git）          │
│  4. 用户级          - ~/.gitea-mcp/config.json（全局配置）         │
└─────────────────────────────────────────────────────────────────┘
```

## 配置文件位置

| 级别 | 文件路径 | 用途 | 是否提交 Git |
|------|---------|------|-------------|
| **环境变量** | MCP 客户端配置 | 最直接的配置方式 | - |
| **项目本地** | `.gitea-mcp.local.json` | 私有配置，存放 Token | ❌ 不提交 |
| **项目公共** | `.gitea-mcp.json` | 公共配置，存放服务器地址、仓库信息 | ✅ 提交 |
| **全局配置** | `~/.gitea-mcp/config.json` | 用户级配置，管理多个服务器和 Token | - |

## 配置优先级详解

### 服务器地址 (`baseUrl`)

```
环境变量 GITEA_BASE_URL > 项目配置 url > 全局默认服务器 url
```

### 默认上下文 (`owner`/`repo`/`org`)

```
环境变量 > 项目本地 overrides > 项目配置 project.*
```

### API Token

#### Token 配置层级概览

| 优先级 | 层级 | 配置文件 | 提交 Git | 存储 Token | 说明 |
|:------:|------|----------|:--------:|:----------:|------|
| 1 | 工具参数级 | - | - | ✅ | 临时覆盖，调试测试 |
| 2 | 本地项目级 | `.gitea-mcp.local.json` | ❌ | ✅ | **推荐存放 Token** |
| 3 | 项目级 | `.gitea-mcp.json` | ✅ | ❌ | 团队共享配置 |
| 4 | 用户级 | `~/.gitea-mcp/config.json` | - | ✅ | 多服务器管理 |

> **Token 存放建议：** 开发环境用本地项目级，CI/CD 用环境变量

#### Token 完整解析优先级

| 优先级 | 来源 | 说明 |
|--------|------|------|
| 1 (最高) | 工具参数直接传入 | 临时覆盖，最高优先级 |
| 2 | 环境变量 `GITEA_API_TOKEN` | MCP 客户端配置的环境变量 |
| 3 | `.gitea-mcp.local.json` → `apiToken` | 本地项目级直接值 |
| 4 | `.gitea-mcp.local.json` → `apiTokenEnv` | 本地项目级环境变量引用 |
| 5 | `.gitea-mcp.local.json` → `tokenRef` | 本地项目级全局 Token 引用 |
| 6 | `.gitea-mcp.json` → `tokenRef` | 项目级全局 Token 引用 |
| 7 (最低) | `~/.gitea-mcp/config.json` 默认 Token | 用户级默认服务器默认 Token |

#### 层级内 Token 解析优先级

在 `.gitea-mcp.local.json` 内部，Token 字段的解析优先级：

| 优先级 | 字段 | 说明 | 示例 |
|--------|------|------|------|
| 1 (最高) | `gitea.apiToken` | 直接存储 Token 值 | `"apiToken": "gta_xxxxx"` |
| 2 | `gitea.apiTokenEnv` | 引用环境变量名 | `"apiTokenEnv": "MY_TOKEN"` |
| 3 (最低) | `gitea.tokenRef` | 引用全局配置 Token ID | `"tokenRef": "uuid-123"` |

## 环境变量

Gitea MCP Tool 支持以下环境变量：

| 变量名 | 必需 | 说明 | 示例 |
|--------|------|------|------|
| `GITEA_BASE_URL` | ✅ | Gitea 服务器 URL | `https://gitea.example.com` |
| `GITEA_API_TOKEN` | ✅* | API 访问令牌 | `your_token_here` |
| `GITEA_TOKEN` | ✅* | API 访问令牌（别名） | `your_token_here` |
| `GITEA_USERNAME` | ❌ | 用户名（Basic Auth） | `admin` |
| `GITEA_PASSWORD` | ❌ | 密码（Basic Auth） | `password` |
| `GITEA_DEFAULT_OWNER` | ❌ | 默认仓库所有者 | `MyOrg` |
| `GITEA_DEFAULT_REPO` | ❌ | 默认仓库名称 | `my-project` |
| `GITEA_DEFAULT_ORG` | ❌ | 默认组织 | `MyOrg` |
| `GITEA_DEFAULT_PROJECT` | ❌ | 默认项目 ID | `1` |
| `GITEA_TIMEOUT` | ❌ | API 超时时间（毫秒） | `30000` |
| `LOG_LEVEL` | ❌ | 日志级别 | `info` |

> *注：`GITEA_API_TOKEN` 和 `GITEA_USERNAME`+`GITEA_PASSWORD` 二选一

## 项目配置文件

### .gitea-mcp.json（公共配置）

在项目根目录创建 `.gitea-mcp.json` 文件，用于存放可提交到 Git 的公共配置：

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

### .gitea-mcp.local.json（私有配置）

在项目根目录创建 `.gitea-mcp.local.json` 文件，用于存放敏感信息（此文件应加入 `.gitignore`）：

```json
{
  "gitea": {
    "apiToken": "your_token_here",
    "tokenRef": "token-uuid-from-global-config",
    "apiTokenEnv": "MY_GITEA_TOKEN"
  },
  "overrides": {
    "owner": "AnotherOwner",
    "repo": "another-repo",
    "url": "https://another-gitea.example.com"
  }
}
```

**字段说明**：
- `apiToken`: 直接存储 Token（不推荐）
- `tokenRef`: 引用全局配置中的 Token ID
- `apiTokenEnv`: 引用环境变量名，如 `${MY_TOKEN}` 格式

## 全局配置文件

### ~/.gitea-mcp/config.json

全局配置用于管理多个 Gitea 服务器和 Token：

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
  "recentProjects": [],
  "settings": {
    "language": "zh",
    "autoSave": true,
    "autoDetectFromGit": true,
    "apiTimeout": 30000,
    "logLevel": "info"
  }
}
```

## MCP 客户端配置

### Claude Desktop

**macOS 配置文件**: `~/Library/Application Support/Claude/claude_desktop_config.json`

**Windows 配置文件**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "gitea-mcp-tool": {
      "command": "gitea-mcp",
      "env": {
        "GITEA_BASE_URL": "https://your-gitea-server.com",
        "GITEA_API_TOKEN": "your_token_here"
      }
    }
  }
}
```

### Claude CLI

**配置文件**: `~/.claude.json`

```json
{
  "mcpServers": {
    "gitea-mcp-tool": {
      "type": "stdio",
      "command": "gitea-mcp",
      "env": {
        "GITEA_BASE_URL": "https://your-gitea-server.com",
        "GITEA_API_TOKEN": "your_token_here"
      }
    }
  }
}
```

### Cline (VSCode)

在 VSCode 设置中配置：

```json
{
  "cline.mcpServers": {
    "gitea-mcp-tool": {
      "command": "gitea-mcp",
      "env": {
        "GITEA_BASE_URL": "https://your-gitea-server.com",
        "GITEA_API_TOKEN": "your_token_here"
      }
    }
  }
}
```

### Cursor / Windsurf

在对应 IDE 设置中添加 MCP 服务器配置，格式与 Claude Desktop 类似。

## 使用工具初始化配置

### gitea_init

在 AI 对话中使用 `gitea_init` 工具可以自动创建项目配置：

```
gitea_init
```

该工具会：
1. 自动检测 Git 仓库信息
2. 创建 `.gitea-mcp.json` 配置文件
3. 设置默认上下文

### gitea config init (CLI)

使用命令行初始化配置：

```bash
gitea-mcp config init
```

## 上下文管理

### 获取当前上下文

```
gitea_context_get
```

### 设置上下文

```
gitea_context_set({
  owner: "Kysion",
  repo: "my-project"
})
```

设置上下文后，后续操作可以省略 `owner` 和 `repo` 参数。

## 多服务器配置

如果需要连接多个 Gitea 服务器，可以配置多个 MCP 服务器：

```json
{
  "mcpServers": {
    "gitea-production": {
      "command": "gitea-mcp",
      "env": {
        "GITEA_BASE_URL": "https://gitea.production.com",
        "GITEA_API_TOKEN": "production_token"
      }
    },
    "gitea-staging": {
      "command": "gitea-mcp",
      "env": {
        "GITEA_BASE_URL": "https://gitea.staging.com",
        "GITEA_API_TOKEN": "staging_token"
      }
    }
  }
}
```

## 安全建议

1. **不要提交 Token** - 确保 `.gitea-mcp.local.json` 已加入 `.gitignore`
2. **使用最小权限** - 只授予必要的 Token 权限
3. **定期轮换 Token** - 定期更新 API Token
4. **使用环境变量** - 优先通过环境变量传递敏感信息

**.gitignore 示例**:

```gitignore
# Gitea MCP 本地配置（包含敏感信息）
.gitea-mcp.local.json
```

## 故障排查

### 连接失败

1. 检查 `GITEA_BASE_URL` 是否正确
2. 确认网络可访问 Gitea 服务器
3. 验证 Token 是否有效

### Token 权限不足

检查 Token 权限设置，确保包含所需操作的权限。

### 配置不生效

1. 重启 MCP 客户端
2. 检查配置文件路径是否正确
3. 验证 JSON 格式是否正确
4. 检查配置优先级，高优先级配置会覆盖低优先级

### 查看当前配置

使用 CLI 查看当前生效的配置：

```bash
gitea-mcp config show
```

## 下一步

配置完成后，请参阅 [工具列表](Tools) 了解可用的功能。