# 安装指南

本指南介绍如何安装和配置 Gitea MCP Tool。

## 系统要求

- Node.js >= 20.0.0
- npm 或其他包管理器
- 有效的 Gitea 服务器访问权限
- Gitea API Token

## 安装方式

### 方式一：npm 全局安装（推荐）

```bash
npm install -g gitea-mcp-tool
```

安装后可使用以下命令：
- `gitea-mcp` - MCP 服务器
- `keactl` - CLI 命令行工具

### 方式二：快速安装脚本

```bash
curl -fsSL https://gitea.ktyun.cc/Kysion/entai-gitea-mcp/raw/branch/main/install-quick.sh | bash
```

此脚本会自动：
1. 检测系统环境
2. 下载最新版本
3. 安装到 `~/.gitea-mcp` 目录
4. 添加到系统 PATH

### 方式三：从源码构建

```bash
# 克隆仓库
git clone https://gitea.ktyun.cc/Kysion/entai-gitea-mcp.git
cd entai-gitea-mcp

# 安装依赖
npm install

# 构建
npm run build

# 全局链接（可选）
npm link
```

## 获取 API Token

1. 登录您的 Gitea 服务器
2. 进入 **设置** → **应用**
3. 在 "管理访问令牌" 部分，输入令牌名称
4. 选择所需权限范围（建议选择全部权限以获得完整功能）
5. 点击 **生成令牌**
6. **复制并妥善保存令牌**（令牌只显示一次）

### 推荐的 Token 权限

| 权限范围 | 用途 |
|---------|------|
| `repo` | 仓库读写操作 |
| `admin:org` | 组织管理 |
| `admin:repo_hook` | Webhook 管理 |
| `user` | 用户信息读取 |
| `delete_repo` | 删除仓库 |
| `package` | 包管理 |
| `admin:gpg_key` | GPG 密钥管理 |

## 验证安装

```bash
# 检查版本
gitea-mcp --version

# 或使用 CLI 工具
keactl --version
```

## 升级

### npm 升级

```bash
npm update -g gitea-mcp-tool
```

### 使用工具内置升级

在 AI 对话中使用：
```
gitea_mcp_upgrade
```

## 卸载

```bash
npm uninstall -g gitea-mcp-tool
```

## 常见问题

### Q: 安装后命令找不到？

确保 npm 全局 bin 目录在 PATH 中：
```bash
export PATH="$(npm bin -g):$PATH"
```

### Q: 权限被拒绝？

尝试使用 sudo 或修复 npm 权限：
```bash
# 方式1: 使用 sudo
sudo npm install -g gitea-mcp-tool

# 方式2: 修复 npm 权限
npm config set prefix ~/.npm-global
export PATH=~/.npm-global/bin:$PATH
```

### Q: Node.js 版本过低？

请升级 Node.js 到 20.x 或更高版本：
```bash
# 使用 nvm
nvm install 20
nvm use 20
```

## 下一步

安装完成后，请参阅 [配置说明](Configuration) 配置您的 MCP 客户端。
