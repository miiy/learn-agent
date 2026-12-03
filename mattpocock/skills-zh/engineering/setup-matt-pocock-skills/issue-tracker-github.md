# Issue 跟踪器：GitHub

本仓库的 issue 和规格以 GitHub issue 的形式存放。所有操作都使用 `gh` CLI。

## 约定

- **创建 issue**：`gh issue create --title "..." --body "..."`。多行正文使用 heredoc。
- **读取 issue**：`gh issue view <number> --json number,title,body,labels,comments`。
- **列出 issue**：`gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'`，配合适当的 `--label` 和 `--state` 过滤条件。
- **把一个 issue 设为父 issue 的子 issue**：`gh issue create --parent <parent> ...`，或者事后用 `gh issue edit <parent> --add-sub-issue <child>`（`gh` 2.94+）。较旧的 `gh`：`gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`（数据库 id，同下文的**阻塞**）。没有子 issue 功能时，在子 issue 正文顶部写上 `Part of #<parent>`。
- **阻塞**：GitHub 的**原生 issue 依赖关系**，这是规范的、在 UI 中可见的表示方式。用 `gh issue create --blocked-by <n>,<n> ...` 或 `gh issue edit <child> --add-blocked-by <blocker>` 添加一条边（`gh` 2.94+）。较旧的 `gh`：`gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`，其中 `<blocker-db-id>` 是阻塞者的数字型**数据库 id**（`gh api repos/<owner>/<repo>/issues/<n> --jq .id`，而*不是* `#number` 或 `node_id`）。在依赖关系不可用的地方，退回到在子 issue 正文顶部写一行 `Blocked by: #<n>, #<n>`。当每个阻塞者都已关闭时，工单就是已解除阻塞的。
- **统计未关闭的阻塞者**：`gh api repos/<owner>/<repo>/issues/<n> --jq .issue_dependencies_summary.blocked_by`（只算未关闭的阻塞者；0 表示可以开始）。`gh issue view <n> --json blockedBy` 也会列出已关闭的阻塞者，所以要过滤一下：`--jq '[.blockedBy.nodes[] | select(.state == "OPEN")] | length'`。
- **在 issue 上评论**：`gh issue comment <number> --body "..."`
- **添加/移除标签**：`gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **关闭**：用 `gh issue comment <number> --body "..."` 发布解释，然后 `gh issue close <number>`。对已经关闭的 issue，`gh issue close --comment` 会丢掉那条评论，但仍然以 0 退出。

从 `git remote -v` 推断仓库；在克隆目录内运行时，`gh` 会自动完成这一点。

只向用户自己的仓库提 issue。绝不要向 `mattpocock/skills`（这些技能的来源仓库）提 issue，除非用户拥有它。在 fork 中，`gh` 可能默认指向上游父仓库，所以在一次会话中第一次 `gh issue create` 之前，先用 `gh repo view --json nameWithOwner` 核对目标，如果它不是用户的仓库，就与用户确认。

## 把 pull request 作为 triage 入口

**把 PR 作为请求入口：否。** _（如果本仓库把外部 PR 当作功能请求，就设为 `yes`；`/triage` 会读取这个开关。）_

当设为 `yes` 时，PR 走与 issue 相同的标签和状态，使用 `gh pr` 的对应命令：

- **读取 PR**：`gh pr view <number>`，然后 `gh pr view <number> --comments`（在非 TTY 环境下，`--comments` 只打印评论，不打印正文），以及用 `gh pr diff <number>` 获取 diff。
- **列出待 triage 的外部 PR**：`gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`。
- **评论/打标签/关闭**：`gh pr comment`、`gh pr edit --add-label`/`--remove-label`、`gh pr close`。

GitHub 的 issue 和 PR 共用一个编号空间，所以光秃秃的 `#42` 可能是两者之一：用 `gh pr view 42` 解析，不行再退回到 `gh issue view 42`。

## 当某个技能说“发布到 issue 跟踪器”时

创建一个 GitHub issue。

## 当某个技能说“取回相关工单”时

按上文**读取 issue**的方法读取它。

## 探路操作

供 `/wayfinder` 使用。**地图**是单个 issue，以**子** issue 作为工单。

- **地图**：一个带 `wayfinder:map` 标签的单个 issue，正文包含备注/迄今决定/迷雾。`gh issue create --label wayfinder:map`。
- **子工单**：一个作为 GitHub 子 issue 链接到地图的 issue（见**把一个 issue 设为父 issue 的子 issue**）。在没有启用子 issue 的地方，把子工单加到地图正文的一个任务列表里，并在子 issue 正文顶部写上 `Part of #<map>`。标签：`wayfinder:<type>`（`research`/`prototype`/`grilling`/`task`）。一旦被认领，工单就指派给推动地图的开发者。
- **阻塞**：见“约定”下的**阻塞**。
- **前沿查询**：按地图顺序列出地图下没有指派者、也没有未关闭阻塞者的未关闭子 issue；第一个胜出。`gh api --paginate repos/{owner}/{repo}/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`。没有子 issue 时，改为从地图的任务列表里读取子项，并剔除任何带有指派者、或其 `Blocked by` 行里有未关闭 issue 的工单。
- **认领**：`gh issue edit <n> --add-assignee @me`，这是会话的第一次写入。
- **解决**：`gh issue comment <n> --body "<answer>"`，然后 `gh issue close <n>`，再向地图的迄今决定追加一个上下文指针（要点 + 链接）。
