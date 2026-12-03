# Issue 跟踪器：GitLab

本仓库的 issue 和规格以 GitLab issue 的形式存放。所有操作都使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI。

## 约定

- **创建 issue**：`glab issue create --title "..." --description "..."`。多行描述使用 heredoc。传入 `--description -` 会打开编辑器。
- **读取 issue**：`glab issue view <number> --comments`。需要机器可读的输出时用 `-F json`。
- **列出 issue**：`glab issue list -O json`，配合适当的 `--label` 过滤条件。
- **在 issue 上评论**：`glab issue note <number> --message "..."`。GitLab 把评论叫作“note”。
- **添加/移除标签**：`glab issue update <number> --label "..."` / `--unlabel "..."`。多个标签可以用逗号分隔，也可以重复使用该标志。
- **关闭**：`glab issue close <number>`。`glab issue close` 不接受关闭评论，所以先用 `glab issue note <number> --message "..."` 发布解释，然后关闭。
- **Merge request**：GitLab 把 PR 叫作“merge request”。使用 `glab mr create`、`glab mr view`、`glab mr note` 等，形状与 `gh pr ...` 相同，只是用 `mr` 代替 `pr`，用 `note`/`--message` 代替 `comment`/`--body`。

从 `git remote -v` 推断仓库；在克隆目录内运行时，`glab` 会自动完成这一点。

## 把 merge request 作为 triage 入口

**把 MR 作为请求入口：否。** _（如果本仓库把外部 merge request 当作功能请求，就设为 `yes`；`/triage` 会读取这个开关。）_

当设为 `yes` 时，MR 走与 issue 相同的标签和状态，使用 `glab mr` 的对应命令：

- **读取 MR**：`glab mr view <number> --comments`，以及用 `glab mr diff <number>` 获取 diff。
- **列出待 triage 的外部 MR**：`glab mr list -O json`，然后只保留作者不是项目成员/所有者的 MR（贡献者的 MR，而不是维护者进行中的工作）。
- **评论/打标签/关闭**：`glab mr note`、`glab mr update --label`/`--unlabel`、`glab mr close`。

与 GitHub 不同，GitLab 对 issue 和 MR 分别编号，所以只要知道维护者指的是哪一个入口，`#42` 就没有歧义。

## 当某个技能说“发布到 issue 跟踪器”时

创建一个 GitLab issue。

## 当某个技能说“取回相关工单”时

运行 `glab issue view <number> --comments`。

## 探路操作

供 `/wayfinder` 使用。**地图**是单个 issue，以**子** issue 作为工单。

- **地图**：一个带 `wayfinder:map` 标签的单个 issue，正文包含备注/迄今决定/迷雾。`glab issue create --label wayfinder:map`。（在带原生 epic 的 GitLab 版本上，也可以用一个 epic 来承载地图；带标签的 issue 则在任何地方都适用。）
- **子工单**：一个在描述顶部写有 `Part of #<map>` 的 issue，链接到地图（`glab issue create --linked-issues <map> --link-type relates_to`），并带 `wayfinder:<type>` 标签（`research`/`prototype`/`grilling`/`task`）。一旦被认领，工单就指派给推动地图的开发者。
- **阻塞**：GitLab 的**原生阻塞链接**，这是规范的、在 UI 中可见的表示方式。用 `/blocked_by #<n>` 快捷操作添加，以 note 的形式发布（`glab issue note <child> --message "/blocked_by #<blocker>"`）。原生阻塞链接是 Premium/Ultimate 版的功能；在免费版上（或在不可用的地方）退回到在描述顶部写一行 `Blocked by: #<n>, #<n>`。当每个阻塞者都已关闭时，工单就是已解除阻塞的。
- **前沿查询**：用 `glab api projects/:id/issues/<map>/links` 列出地图的子项，只保留带 `wayfinder:<type>` 标签的未关闭 issue；剔除任何带有未关闭阻塞者的：指向未关闭 issue 的原生 `blocked_by` 链接（`glab api projects/:id/issues/<child-iid>/links`），或 `Blocked by` 行里的未关闭 issue，或有指派者；按地图顺序第一个胜出。
- **认领**：`glab issue update <n> --assignee @me`，这是会话的第一次写入。
- **解决**：`glab issue note <n> --message "<answer>"`，然后 `glab issue close <n>`，再向地图的迄今决定追加一个上下文指针（要点 + 链接）。
