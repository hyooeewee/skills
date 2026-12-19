# Issue 追踪器：GitHub

本仓库的 Issues 和规格说明以 GitHub Issue 形式存在。所有操作请使用 `gh` CLI。

## 约定

* **创建 Issue**：`gh issue create --title "..." --body "..."`。多行正文请使用 heredoc。
* 读取 Issue\*\*：`gh issue view <number> --json number,title,body,labels,comments`。
* **列出 Issues**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，并按需使用 `--label` 和 `--state` 过滤器。
* 将 Issue 设为父 Issue 的子 Issue\*\*：`gh issue create --parent <parent> ...`，或事后使用 `gh issue edit <parent> --add-sub-issue <child>`（`gh` 2.94+）。旧版 `gh`：`gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`（数据库 ID，见下文 **Blocking**）。若不支持子 Issue，请在子 Issue 正文顶部添加 `Part of #<parent>`。
* 阻塞关系\*\*：GitHub 的**原生 Issue 依赖**，即规范的、UI 可见的表示形式。使用 `gh issue create --blocked-by <n>,<n> ...` 或 `gh issue edit <child> --add-blocked-by <blocker>` 添加依赖边（`gh` 2.94+）。旧版 `gh`：`gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`，其中 `<blocker-db-id>` 是阻塞者的数字**数据库 ID**（`gh api repos/<owner>/<repo>/issues/<n> --jq .id`，*不是* `#number` 或 `node_id`）。若不支持依赖关系，请在子 Issue 正文顶部添加 `Blocked by: #<n>, #<n>` 行。当所有阻塞者关闭时，工单即解除阻塞。
* 统计未关闭的阻塞者数量\*\*：`gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`（仅统计未关闭的阻塞者；0 表示可开始）。`gh issue view <n> --json blockedBy` 也会列出已关闭的阻塞者，因此需过滤：`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`。
* **评论 Issue**：`gh issue comment <number> --body "..."`
* **添加 / 移除标签**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`
* 关闭\*\*：先用 `gh issue comment <number> --body "..."` 发布说明，再用 `gh issue close <number>` 关闭。对已关闭的 Issue，`gh issue close --comment` 会添加评论并仍返回 0。

从 `git remote -v` 推断仓库；当在克隆目录中运行时，`gh` 会自动完成此操作。

仅在用户自己的仓库中创建 Issue。除非用户拥有 `mattpocock/skills`（这些技能的来源仓库），否则切勿在其中创建 Issue。在 fork 仓库中，`gh` 可能默认指向上游父仓库，因此在会话的首次 `gh issue create` 之前，请用 `gh repo view --json nameWithOwner` 检查目标仓库，如果不是用户的仓库，请与用户确认。

## 将 Pull Request 作为分流入口

**是否将 PR 作为请求入口：否。** *（如果此仓库将外部 PR 视为功能请求，则设为 `yes`；`/triage` 会读取此标志。）*

当设为 `yes` 时，PR 与 Issue 使用相同的标签和状态，使用 `gh pr` 对应的命令：

* 读取 PR\*\*：`gh pr view <number>`，然后 `gh pr view <number> --comments`（在非 TTY 环境下，`--comments` 仅打印评论而非正文），以及 `gh pr diff <number>` 查看差异。
* 列出待分流的外部 PR\*\*：`gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
* **评论 / 标签 / 关闭**：`gh pr comment`、`gh pr edit --add-label`/`--remove-label`、`gh pr close`。

GitHub 在 Issue 和 PR 之间共享同一个编号空间，因此单独的 `#42` 可能指向 Issue 也可能指向 PR：请先用 `gh pr view 42` 尝试解析，如果不行再回退到 `gh issue view 42`。

## 当某个技能说“发布到 issue tracker”时

创建一个 GitHub Issue。

## 当某个技能说“获取相关工单”时

按上文 **读取 Issue** 的方式读取。

## 寻路操作

由 `/wayfinder` 使用。**地图**是一个单一的 issue，**子** issues 作为工单。

* **地图**：一个标记为 `wayfinder:map` 的 Issue，承载 Notes / Decisions-so-far / Fog 正文。`gh issue create --label wayfinder:map`。
* 子工单\*\*：作为 GitHub 子 Issue 关联到地图的 Issue（见 **将 Issue 设为父 Issue 的子 Issue**）。若不支持子 Issue，请将子工单添加到地图正文的任务列表中，并在子工单正文顶部添加 `Part of #<map>`。标签：`wayfinder:<type>`（`research`/`prototype`/`grilling`/`task`）。认领后，工单将分配给驱动开发者。
* 阻塞关系\*\*：见约定中的 **阻塞关系**。
* 前沿查询\*\*：按地图顺序列出无负责人且无未关闭阻塞者的地图开放子 Issue；第一个为胜者。`gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`。若不支持子 Issue，改从地图的任务列表读取子工单，并剔除有负责人或其 `Blocked by` 行中有未关闭 Issue 的工单。
* **Claim**：`gh issue edit <n> --add-assignee @me`，这是会话中的首次写入。
* 解决\*\*：`gh issue comment <n> --body "<answer>"`，然后 `gh issue close <n>`，再在地图的 `## Decisions so far` 标题下添加上下文指针（gist + 链接）。
