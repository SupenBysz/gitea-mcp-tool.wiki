# API 参考

本文档提供 Gitea MCP Tool 各类工具的详细使用示例。

## 上下文管理

### 设置上下文

设置上下文后，后续操作可以省略 `owner` 和 `repo` 参数。

```typescript
gitea_context_set({
  owner: "Kysion",
  repo: "my-project"
})
```

### 获取当前上下文

```typescript
gitea_context_get()
// 返回: { owner: "Kysion", repo: "my-project", org: null, project: null }
```

## 仓库操作

### 创建仓库

```typescript
gitea_repo_create({
  name: "new-repo",
  description: "仓库描述",
  private: false,
  auto_init: true,
  gitignores: "Node",
  license: "MIT"
})
```

### 获取仓库信息

```typescript
gitea_repo_get({
  owner: "Kysion",
  repo: "my-project"
})
```

### 搜索仓库

```typescript
gitea_repo_search({
  q: "mcp",
  limit: 10,
  includeDesc: true
})
```

## Issue 操作

### 创建 Issue

```typescript
gitea_issue_create({
  title: "Bug: 登录失败",
  body: "## 问题描述\n\n在移动端无法登录...\n\n## 复现步骤\n\n1. 打开移动端\n2. 点击登录\n3. 出现错误",
  assignees: ["developer1", "developer2"],
  labels: [1, 2],
  milestone: 1
})
```

### 列出 Issues

```typescript
gitea_issue_list({
  state: "open",      // open, closed, all
  labels: "bug,urgent",
  page: 1,
  limit: 20
})
```

### 更新 Issue

```typescript
gitea_issue_update({
  index: 42,
  title: "Bug: 登录失败 [已确认]",
  state: "closed",
  assignees: ["developer1"]
})
```

### 添加评论

```typescript
gitea_issue_comment({
  index: 42,
  body: "已修复，请验证。\n\n修复提交: abc1234"
})
```

## Pull Request 操作

### 创建 PR

```typescript
gitea_pr_create({
  title: "feat: 添加用户认证功能",
  head: "feature/auth",
  base: "main",
  body: "## 变更内容\n\n- 添加登录功能\n- 添加注册功能\n\n## 测试\n\n- [x] 单元测试\n- [x] 集成测试",
  assignees: ["reviewer1"],
  labels: [3]
})
```

### 合并 PR

```typescript
gitea_pr_merge({
  index: 15,
  Do: "squash",  // merge, rebase, rebase-merge, squash
  MergeTitleField: "feat: 添加用户认证功能 (#15)",
  MergeMessageField: "* 添加登录功能\n* 添加注册功能"
})
```

### 提交 Review

```typescript
gitea_pr_review({
  index: 15,
  event: "APPROVE",  // APPROVE, REQUEST_CHANGES, COMMENT
  body: "LGTM! 代码质量很好。",
  comments: [
    {
      path: "src/auth.ts",
      body: "这里可以考虑添加错误处理",
      new_line_num: 42
    }
  ]
})
```

## 项目看板操作

### 创建项目

```typescript
gitea_project_create({
  title: "Sprint 2024-Q1",
  description: "2024年第一季度开发计划"
})
```

### 创建列

```typescript
gitea_project_column_create({
  id: 1,  // 项目 ID
  title: "In Review"
})
```

### 添加 Issue 到项目

```typescript
gitea_project_add_issue({
  projectId: 1,
  columnId: 2,
  issueIndex: 42
})
```

## Wiki 操作

### 创建 Wiki 页面

```typescript
gitea_wiki_create({
  title: "快速开始",
  content: "# 快速开始指南\n\n## 安装\n\n```bash\nnpm install\n```\n\n## 配置\n\n...",
  message: "docs: 添加快速开始指南"
})
```

### 获取 Wiki 内容

```typescript
gitea_wiki_get({
  page: "快速开始"
})
```

### 更新 Wiki 页面

```typescript
gitea_wiki_update({
  pageName: "快速开始",
  content: "# 更新后的内容...",
  message: "docs: 更新快速开始指南"
})
```

## 分支操作

### 创建分支

```typescript
gitea_branch_create({
  new_branch_name: "feature/new-feature",
  old_branch_name: "main"
})
```

### 创建分支保护规则

```typescript
gitea_branch_protection_create({
  rule_name: "main",
  required_approvals: 2,
  dismiss_stale_approvals: true,
  block_on_rejected_reviews: true,
  enable_status_check: true,
  status_check_contexts: ["ci/test", "ci/build"]
})
```

## Release 操作

### 创建发布

```typescript
gitea_release_create({
  tag_name: "v1.0.0",
  name: "Version 1.0.0",
  body: "## 新特性\n\n- 功能A\n- 功能B\n\n## 修复\n\n- 修复C",
  draft: false,
  prerelease: false
})
```

## Webhook 操作

### 创建 Webhook

```typescript
gitea_webhook_repo_create({
  type: "gitea",
  config: {
    url: "https://your-webhook-endpoint.com/hook",
    content_type: "json",
    secret: "your-webhook-secret"
  },
  events: ["push", "pull_request", "issues"],
  active: true
})
```

## Actions/工作流操作

### 触发工作流

```typescript
gitea_workflow_dispatch({
  workflow_id: "ci.yml",
  ref: "main",
  inputs: {
    environment: "production",
    debug: "true"
  }
})
```

### 获取运行日志

```typescript
gitea_job_logs({
  job_id: "123"
})
```

## 标签操作

### 创建仓库标签

```typescript
gitea_label_repo_create({
  name: "priority:high",
  color: "ff0000",
  description: "高优先级任务"
})
```

### 给 Issue 添加标签

```typescript
gitea_label_issue_add({
  index: 42,
  labels: [1, 2, 3]
})
```

## 组织和团队操作

### 创建组织

```typescript
gitea_org_create({
  username: "my-org",
  full_name: "My Organization",
  description: "组织描述",
  visibility: "public"
})
```

### 创建团队

```typescript
gitea_team_create({
  org: "my-org",
  name: "developers",
  description: "开发团队",
  permission: "write"
})
```

### 添加团队成员

```typescript
gitea_team_add_member({
  id: 1,  // 团队 ID
  username: "new-member"
})
```

## 错误处理

所有工具调用失败时会返回包含 `isError: true` 的响应：

```typescript
{
  content: [{
    type: "text",
    text: "Error: Repository not found"
  }],
  isError: true
}
```

建议在使用时处理可能的错误情况。

## 分页

支持分页的工具通常接受以下参数：

- `page`: 页码（从 1 开始）
- `limit`: 每页条目数（通常最大 50）

```typescript
gitea_issue_list({
  page: 2,
  limit: 50
})
```

## 更多示例

完整的工具列表和参数说明请参阅 [工具列表](Tools)。
