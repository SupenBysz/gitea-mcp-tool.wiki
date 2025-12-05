# 工具列表

Gitea MCP Tool 提供 199 个工具，覆盖 Gitea 99% 的 API。以下按功能分类列出所有工具。

## 初始化和配置 (3)

| 工具名 | 说明 |
|--------|------|
| `gitea_init` | 初始化项目配置文件 |
| `gitea_mcp_upgrade` | 升级 MCP 工具到最新版本 |
| `gitea_context_get` | 获取当前默认上下文 |
| `gitea_context_set` | 设置默认上下文 |

## 用户管理 (4)

| 工具名 | 说明 |
|--------|------|
| `gitea_user_current` | 获取当前认证用户信息 |
| `gitea_user_get` | 获取指定用户详情 |
| `gitea_user_orgs` | 列出用户所属组织 |

## 仓库管理 (6)

| 工具名 | 说明 |
|--------|------|
| `gitea_repo_create` | 创建新仓库 |
| `gitea_repo_get` | 获取仓库详情 |
| `gitea_repo_list` | 列出仓库 |
| `gitea_repo_delete` | 删除仓库 |
| `gitea_repo_search` | 搜索仓库 |
| `gitea_repo_update` | 更新仓库元数据 |

## Issue 管理 (6)

| 工具名 | 说明 |
|--------|------|
| `gitea_issue_create` | 创建 Issue |
| `gitea_issue_get` | 获取 Issue 详情 |
| `gitea_issue_list` | 列出 Issues |
| `gitea_issue_update` | 更新 Issue |
| `gitea_issue_comment` | 添加 Issue 评论 |
| `gitea_issue_close` | 关闭 Issue |

## Pull Request 管理 (6)

| 工具名 | 说明 |
|--------|------|
| `gitea_pr_create` | 创建 Pull Request |
| `gitea_pr_get` | 获取 PR 详情 |
| `gitea_pr_list` | 列出 PRs |
| `gitea_pr_update` | 更新 PR |
| `gitea_pr_merge` | 合并 PR |
| `gitea_pr_review` | 提交 PR Review |

## 里程碑管理 (5)

| 工具名 | 说明 |
|--------|------|
| `gitea_milestone_create` | 创建里程碑 |
| `gitea_milestone_get` | 获取里程碑详情 |
| `gitea_milestone_list` | 列出里程碑 |
| `gitea_milestone_update` | 更新里程碑 |
| `gitea_milestone_delete` | 删除里程碑 |

## 项目看板管理 (6)

| 工具名 | 说明 |
|--------|------|
| `gitea_project_create` | 创建项目看板 |
| `gitea_project_get` | 获取项目详情 |
| `gitea_project_list` | 列出项目 |
| `gitea_project_update` | 更新项目 |
| `gitea_project_delete` | 删除项目 |
| `gitea_project_columns` | 列出项目列 |
| `gitea_project_column_create` | 创建项目列 |
| `gitea_project_add_issue` | 添加 Issue 到项目列 |

## Wiki 管理 (7)

| 工具名 | 说明 |
|--------|------|
| `gitea_wiki_create` | 创建 Wiki 页面 |
| `gitea_wiki_get` | 获取 Wiki 页面内容 |
| `gitea_wiki_list` | 列出 Wiki 页面 |
| `gitea_wiki_update` | 更新 Wiki 页面 |
| `gitea_wiki_delete` | 删除 Wiki 页面 |
| `gitea_wiki_revisions` | 获取 Wiki 修订历史 |
| `gitea_wiki_get_revision` | 获取特定版本内容 |
| `gitea_wiki_search` | 搜索 Wiki 页面 |

## 组织管理 (6)

| 工具名 | 说明 |
|--------|------|
| `gitea_org_get` | 获取组织详情 |
| `gitea_org_members` | 列出组织成员 |
| `gitea_org_create` | 创建组织 |
| `gitea_org_update` | 更新组织 |
| `gitea_org_delete` | 删除组织 |
| `gitea_org_repos` | 列出组织仓库 |

## 团队管理 (10)

| 工具名 | 说明 |
|--------|------|
| `gitea_team_create` | 创建团队 |
| `gitea_team_get` | 获取团队详情 |
| `gitea_team_list` | 列出组织团队 |
| `gitea_team_update` | 更新团队 |
| `gitea_team_delete` | 删除团队 |
| `gitea_team_members` | 列出团队成员 |
| `gitea_team_add_member` | 添加团队成员 |
| `gitea_team_remove_member` | 移除团队成员 |
| `gitea_team_repos` | 列出团队仓库 |
| `gitea_team_add_repo` | 添加仓库到团队 |
| `gitea_team_remove_repo` | 从团队移除仓库 |

## 标签管理 (11)

| 工具名 | 说明 |
|--------|------|
| `gitea_label_repo_create` | 创建仓库标签 |
| `gitea_label_repo_list` | 列出仓库标签 |
| `gitea_label_repo_get` | 获取仓库标签详情 |
| `gitea_label_repo_update` | 更新仓库标签 |
| `gitea_label_repo_delete` | 删除仓库标签 |
| `gitea_label_org_create` | 创建组织标签 |
| `gitea_label_org_list` | 列出组织标签 |
| `gitea_label_org_get` | 获取组织标签详情 |
| `gitea_label_org_update` | 更新组织标签 |
| `gitea_label_org_delete` | 删除组织标签 |
| `gitea_label_issue_add` | 给 Issue 添加标签 |
| `gitea_label_issue_replace` | 替换 Issue 所有标签 |
| `gitea_label_issue_remove` | 移除 Issue 标签 |
| `gitea_label_issue_clear` | 清空 Issue 所有标签 |

## Webhook 管理 (10)

| 工具名 | 说明 |
|--------|------|
| `gitea_webhook_repo_create` | 创建仓库 Webhook |
| `gitea_webhook_repo_list` | 列出仓库 Webhooks |
| `gitea_webhook_repo_get` | 获取仓库 Webhook 详情 |
| `gitea_webhook_repo_update` | 更新仓库 Webhook |
| `gitea_webhook_repo_delete` | 删除仓库 Webhook |
| `gitea_webhook_repo_test` | 测试仓库 Webhook |
| `gitea_webhook_org_create` | 创建组织 Webhook |
| `gitea_webhook_org_list` | 列出组织 Webhooks |
| `gitea_webhook_org_get` | 获取组织 Webhook 详情 |
| `gitea_webhook_org_update` | 更新组织 Webhook |
| `gitea_webhook_org_delete` | 删除组织 Webhook |

## Release 管理 (8)

| 工具名 | 说明 |
|--------|------|
| `gitea_release_create` | 创建发布 |
| `gitea_release_get` | 获取发布详情（按 ID）|
| `gitea_release_get_by_tag` | 获取发布详情（按标签）|
| `gitea_release_list` | 列出发布 |
| `gitea_release_update` | 更新发布 |
| `gitea_release_delete` | 删除发布 |
| `gitea_release_attachments` | 列出发布附件 |
| `gitea_release_attachment_get` | 获取附件详情 |
| `gitea_release_attachment_delete` | 删除附件 |

## 分支管理 (10)

| 工具名 | 说明 |
|--------|------|
| `gitea_branch_list` | 列出分支 |
| `gitea_branch_create` | 创建分支 |
| `gitea_branch_get` | 获取分支详情 |
| `gitea_branch_delete` | 删除分支 |
| `gitea_branch_rename` | 重命名分支 |
| `gitea_branch_protection_list` | 列出分支保护规则 |
| `gitea_branch_protection_create` | 创建分支保护规则 |
| `gitea_branch_protection_get` | 获取分支保护规则 |
| `gitea_branch_protection_update` | 更新分支保护规则 |
| `gitea_branch_protection_delete` | 删除分支保护规则 |

## 文件内容管理 (6)

| 工具名 | 说明 |
|--------|------|
| `gitea_contents_get` | 获取文件/目录内容 |
| `gitea_contents_create` | 创建文件 |
| `gitea_contents_update` | 更新文件 |
| `gitea_contents_delete` | 删除文件 |
| `gitea_contents_raw` | 获取原始文件内容 |
| `gitea_repo_archive` | 下载仓库归档 |

## 提交管理 (6)

| 工具名 | 说明 |
|--------|------|
| `gitea_commit_list` | 列出提交 |
| `gitea_commit_get` | 获取提交详情 |
| `gitea_commit_diff` | 获取提交 diff/patch |
| `gitea_commit_status_combined` | 获取提交合并状态 |
| `gitea_commit_status_list` | 列出提交状态 |
| `gitea_commit_status_create` | 创建提交状态 |

## 标签 (Tag) 管理 (9)

| 工具名 | 说明 |
|--------|------|
| `gitea_tag_list` | 列出标签 |
| `gitea_tag_create` | 创建标签 |
| `gitea_tag_get` | 获取标签详情 |
| `gitea_tag_delete` | 删除标签 |
| `gitea_tag_annotated_get` | 获取注释标签对象 |
| `gitea_tag_protection_list` | 列出标签保护规则 |
| `gitea_tag_protection_create` | 创建标签保护规则 |
| `gitea_tag_protection_get` | 获取标签保护规则 |
| `gitea_tag_protection_update` | 更新标签保护规则 |
| `gitea_tag_protection_delete` | 删除标签保护规则 |

## 通知管理 (7)

| 工具名 | 说明 |
|--------|------|
| `gitea_notification_list` | 列出用户通知 |
| `gitea_notification_mark` | 标记通知状态 |
| `gitea_notification_check_new` | 检查新通知 |
| `gitea_notification_thread_get` | 获取通知线程 |
| `gitea_notification_thread_mark_read` | 标记线程已读 |
| `gitea_notification_repo_list` | 列出仓库通知 |
| `gitea_notification_repo_mark` | 标记仓库通知状态 |

## 协作者管理 (5)

| 工具名 | 说明 |
|--------|------|
| `gitea_collaborator_list` | 列出协作者 |
| `gitea_collaborator_check` | 检查是否为协作者 |
| `gitea_collaborator_add` | 添加协作者 |
| `gitea_collaborator_delete` | 移除协作者 |
| `gitea_collaborator_permission` | 获取协作者权限 |

## Actions/工作流管理 (20+)

| 工具名 | 说明 |
|--------|------|
| `gitea_workflow_list` | 列出工作流 |
| `gitea_workflow_get` | 获取工作流详情 |
| `gitea_workflow_enable` | 启用工作流 |
| `gitea_workflow_disable` | 禁用工作流 |
| `gitea_workflow_dispatch` | 触发工作流 |
| `gitea_run_list` | 列出运行记录 |
| `gitea_run_get` | 获取运行详情 |
| `gitea_run_delete` | 删除运行记录 |
| `gitea_run_artifacts` | 列出运行产物 |
| `gitea_run_jobs` | 列出运行任务 |
| `gitea_job_list` | 列出仓库任务 |
| `gitea_job_get` | 获取任务详情 |
| `gitea_job_logs` | 获取任务日志 |
| `gitea_artifact_list` | 列出仓库产物 |
| `gitea_artifact_get` | 获取产物详情 |
| `gitea_artifact_download` | 下载产物 |
| `gitea_artifact_delete` | 删除产物 |
| `gitea_secret_list` | 列出 Secrets |
| `gitea_secret_update` | 创建/更新 Secret |
| `gitea_secret_delete` | 删除 Secret |
| `gitea_variable_list` | 列出变量 |
| `gitea_variable_get` | 获取变量 |
| `gitea_variable_create` | 创建变量 |
| `gitea_variable_update` | 更新变量 |
| `gitea_variable_delete` | 删除变量 |

## 密钥管理 (12)

| 工具名 | 说明 |
|--------|------|
| `gitea_ssh_key_list` | 列出 SSH 公钥 |
| `gitea_ssh_key_get` | 获取 SSH 公钥 |
| `gitea_ssh_key_create` | 创建 SSH 公钥 |
| `gitea_ssh_key_delete` | 删除 SSH 公钥 |
| `gitea_deploy_key_list` | 列出部署密钥 |
| `gitea_deploy_key_get` | 获取部署密钥 |
| `gitea_deploy_key_create` | 创建部署密钥 |
| `gitea_deploy_key_delete` | 删除部署密钥 |
| `gitea_gpg_key_list` | 列出 GPG 密钥 |
| `gitea_gpg_key_get` | 获取 GPG 密钥 |
| `gitea_gpg_key_create` | 创建 GPG 密钥 |
| `gitea_gpg_key_delete` | 删除 GPG 密钥 |

## 社交功能 (8)

| 工具名 | 说明 |
|--------|------|
| `gitea_starred_list` | 列出 Star 的仓库 |
| `gitea_starred_check` | 检查是否已 Star |
| `gitea_starred_star` | Star 仓库 |
| `gitea_starred_unstar` | 取消 Star |
| `gitea_following_list` | 列出关注的用户 |
| `gitea_followers_list` | 列出粉丝 |
| `gitea_following_check` | 检查是否关注 |
| `gitea_following_follow` | 关注用户 |
| `gitea_following_unfollow` | 取消关注 |

## 话题管理 (4)

| 工具名 | 说明 |
|--------|------|
| `gitea_topics_list` | 列出仓库话题 |
| `gitea_topics_replace` | 替换所有话题 |
| `gitea_topics_add` | 添加话题 |
| `gitea_topics_delete` | 删除话题 |

## 包管理 (4)

| 工具名 | 说明 |
|--------|------|
| `gitea_package_list` | 列出包 |
| `gitea_package_get` | 获取包详情 |
| `gitea_package_delete` | 删除包 |
| `gitea_package_files` | 列出包文件 |

## Token 管理 (3)

| 工具名 | 说明 |
|--------|------|
| `gitea_token_create` | 创建 API Token |
| `gitea_token_list` | 列出 API Tokens |
| `gitea_token_delete` | 删除 API Token |

## 管理员工具 (3)

| 工具名 | 说明 |
|--------|------|
| `gitea_admin_user_create` | 创建用户（管理员）|
| `gitea_admin_user_delete` | 删除用户（管理员）|
| `gitea_admin_user_edit` | 编辑用户（管理员）|

---

## 使用示例

### 设置上下文后操作

```typescript
// 设置上下文
gitea_context_set({ owner: "Kysion", repo: "my-project" })

// 后续操作可省略 owner 和 repo
gitea_issue_list({ state: "open" })
gitea_pr_list({ state: "open" })
```

### 完整参数调用

```typescript
gitea_issue_create({
  owner: "Kysion",
  repo: "my-project",
  title: "Bug: 登录失败",
  body: "详细描述...",
  assignees: ["developer1"],
  labels: [1, 2]
})
```

更多示例请参阅 [API 参考](API-Reference)。
