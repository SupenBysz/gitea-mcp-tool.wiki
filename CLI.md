# CLI 指南

`keactl` 是 Gitea MCP Tool 提供的命令行工具，可直接在终端中执行 Gitea 操作。

## 安装

安装 `gitea-mcp-tool` 后，`keactl` 命令自动可用：

```bash
npm install -g gitea-mcp-tool
keactl --version
```

## 全局选项

```bash
keactl [options] [command]

Options:
  -v, --version           显示版本号
  -t, --token <token>     Gitea API Token
  -s, --server <url>      Gitea Server URL
  -o, --owner <owner>     仓库所有者（用户名或组织名）
  -r, --repo <repo>       仓库名称
  --json                  以 JSON 格式输出结果
  --no-color              禁用彩色输出
  -h, --help              显示帮助信息
```

## 环境变量

可通过环境变量配置默认值：

```bash
export GITEA_BASE_URL="https://your-gitea-server.com"
export GITEA_API_TOKEN="your_token_here"
```

## 命令参考

### 配置管理 (config)

```bash
# 初始化项目配置
keactl config init [options]
  --gitea-url <url>    Gitea 服务器 URL
  --owner <owner>      仓库所有者
  --repo <repo>        仓库名称
  --force              强制覆盖已有配置

# 显示当前配置
keactl config show
```

### 上下文管理 (context)

```bash
# 获取当前上下文
keactl context get

# 设置默认上下文
keactl context set [options]
  -o, --owner <owner>    默认所有者
  -r, --repo <repo>      默认仓库
  --org <org>            默认组织
  --project <id>         默认项目 ID
```

### 用户管理 (user)

```bash
# 获取当前用户信息
keactl user current

# 获取指定用户详情
keactl user get <username>
```

### 仓库管理 (repo)

```bash
# 列出仓库
keactl repo list [options]
  -u, --owner <owner>    所有者（留空则列出当前用户的仓库）
  -l, --limit <number>   每页数量 (默认: 20)
  -p, --page <number>    页码 (默认: 1)

# 获取仓库详情
keactl repo get [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称

# 创建仓库
keactl repo create [options]
  -n, --name <name>      仓库名称 (必需)
  -d, --description <desc>  仓库描述
  --private              创建私有仓库
  --auto-init            自动初始化（创建 README）
  -o, --owner <owner>    所有者（组织名，留空则创建在个人账户下）

# 删除仓库
keactl repo delete [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称
  -y, --yes              跳过确认

# 搜索仓库
keactl repo search <query> [options]
  -l, --limit <number>   每页数量 (默认: 10)
  -p, --page <number>    页码 (默认: 1)
```

### Issue 管理 (issue)

```bash
# 列出 Issues
keactl issue list [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称
  -s, --state <state>    状态过滤 (open/closed/all, 默认: open)
  -l, --limit <number>   每页数量 (默认: 20)
  -p, --page <number>    页码 (默认: 1)

# 获取 Issue 详情
keactl issue get <index> [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称

# 创建 Issue
keactl issue create [options]
  -t, --title <title>    Issue 标题 (必需)
  -b, --body <body>      Issue 内容
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称
  -a, --assignees <users...>  指派给（用户名列表）
  -l, --labels <ids...>  标签 ID 列表

# 更新 Issue
keactl issue update <index> [options]
  -t, --title <title>    新标题
  -b, --body <body>      新内容
  -s, --state <state>    新状态 (open/closed)
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称

# 关闭 Issue
keactl issue close <index> [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称

# 添加评论
keactl issue comment <index> [options]
  -b, --body <body>      评论内容 (必需)
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称
```

### Pull Request 管理 (pr)

```bash
# 列出 PRs
keactl pr list [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称
  -s, --state <state>    状态过滤 (open/closed/all, 默认: open)
  -l, --limit <number>   每页数量 (默认: 20)
  -p, --page <number>    页码 (默认: 1)

# 获取 PR 详情
keactl pr get <index> [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称

# 创建 PR
keactl pr create [options]
  -t, --title <title>    PR 标题 (必需)
  --head <branch>        源分支 (必需)
  --base <branch>        目标分支 (必需)
  -b, --body <body>      PR 描述
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称

# 合并 PR
keactl pr merge <index> [options]
  -m, --method <method>  合并方式 (merge/rebase/squash, 默认: merge)
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称
```

### 项目看板管理 (project)

```bash
# 列出项目
keactl project list [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称
  -s, --state <state>    状态过滤 (open/closed/all, 默认: open)

# 获取项目详情
keactl project get <id> [options]
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称

# 创建项目
keactl project create [options]
  -t, --title <title>    项目标题 (必需)
  -d, --description <desc>  项目描述
  -o, --owner <owner>    仓库所有者
  -r, --repo <repo>      仓库名称
```

## 使用示例

### 快速工作流

```bash
# 1. 设置上下文
keactl context set -o Kysion -r my-project

# 2. 列出 Issues
keactl issue list

# 3. 创建新 Issue
keactl issue create -t "Bug: 登录失败" -b "详细描述..."

# 4. 关闭 Issue
keactl issue close 42
```

### JSON 输出用于脚本

```bash
# 获取仓库信息并用 jq 处理
keactl repo get --json | jq '.name'

# 列出所有 Issue 标题
keactl issue list --json | jq '.[].title'
```

### 在 CI/CD 中使用

```yaml
# GitHub Actions / Gitea Actions 示例
- name: Create Release Issue
  run: |
    keactl issue create \
      -t "Release v1.0.0" \
      -b "准备发布 v1.0.0 版本" \
  env:
    GITEA_BASE_URL: ${{ secrets.GITEA_URL }}
    GITEA_API_TOKEN: ${{ secrets.GITEA_TOKEN }}
```

## 配置文件优先级

1. 命令行参数（最高优先级）
2. 环境变量
3. 项目配置文件 (`.gitea-mcp.json`)
4. 全局配置文件

## 故障排查

### 命令找不到

```bash
# 确保 npm bin 在 PATH 中
export PATH="$(npm bin -g):$PATH"
```

### 认证失败

```bash
# 检查 Token 是否设置
echo $GITEA_API_TOKEN

# 测试连接
keactl user current
```

### 权限不足

检查 Token 权限设置，确保包含所需操作的权限范围。
