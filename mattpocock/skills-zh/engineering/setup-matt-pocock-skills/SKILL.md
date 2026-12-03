---
name: setup-matt-pocock-skills
description: "为本仓库配置工程技能：设置它的 issue 跟踪器、triage 标签词汇和领域文档布局。在其他工程技能首次使用之前运行一次。"
disable-model-invocation: true
---

# 设置 Matt Pocock 的技能

搭起工程技能所默认假定的每仓库配置：

- **issue 跟踪器**：issue 存放在哪里（默认是 GitHub；也开箱即用地支持本地 markdown）
- **triage 标签**：用于五个规范 triage 角色的字符串
- **领域文档**：`GLOSSARY.md` 和 ADR 存放在哪里，以及读取它们的消费者规则

这是一个由提示词驱动的技能，不是一个确定性的脚本。先探索，呈现你发现的东西，与用户确认，然后再写。

## 流程

### 1. 探索

查看当前仓库以了解它的起始状态。有什么就读什么；不要假设：

- `git remote -v` 和 `.git/config`：这是一个 GitHub 仓库吗？是哪一个？
- 仓库根目录下的 `AGENTS.md` 和 `CLAUDE.md`：它们存在吗？其中是否已经有 `## Agent skills` 一节？
- 仓库根目录下的 `GLOSSARY.md` 和 `GLOSSARY-MAP.md`，以及旧式的 `CONTEXT.md` / `CONTEXT-MAP.md`。如果存在旧式文件，就提议用 `git mv` 把它改成对应的 `GLOSSARY` 名字，并在 `docs/agents/domain.md` 里改写这些名字。
- `docs/adr/` 以及任何 `src/*/docs/adr/` 目录
- `docs/agents/`：本技能先前的产出是否已经存在？
- `.scratch/`：这是一个标志，说明本地 markdown 的 issue 跟踪器约定已在沿用
- `triage` 技能安装了吗？（与本技能并排的 `triage` 技能文件夹，或者你的可用技能里有 `triage`。）这决定 B 节到底要不要运行。
- Monorepo 迹象：一个 `pnpm-workspace.yaml`、`package.json` 里的 `workspaces` 字段，或者一个内容充实、自带 `src/` 的 `packages/*`。这些只有在一个真正大型的多包仓库里才会出现；它们不存在就意味着单上下文，而几乎所有仓库都是如此。

### 2. 呈现发现并询问

总结哪些存在、哪些缺失。然后按顺序处理各节。一节，一个答案，再到下一节。

每一节都把推荐的答案放在最前面，这样用户一个字就能接受。只在选择确实出现分叉时才给一句说明；当探索已经把事情定下来时，就整节跳过（没装 `triage` 时的 B 节，不是 monorepo 时的 C 节）。

**A 节：issue 跟踪器。**

> 说明：“issue 跟踪器”是本仓库的 issue 存放的地方。`to-tickets`、`triage` 和 `to-spec` 这样的技能从它读、向它写。它们需要知道是去调用 `gh issue create`，还是在 `.scratch/` 下写一个 markdown 文件，还是遵循你描述的某种其他工作流。选你实际用来跟踪本仓库工作的地方。

默认姿态：这些技能是为 GitHub 设计的。如果某个 `git remote` 指向 GitHub，就提议它。如果某个 `git remote` 指向 GitLab（`gitlab.com` 或自托管的主机），就提议 GitLab。否则（或者如果用户另有偏好），提供以下选项：

- **GitHub**：issue 存放在仓库的 GitHub Issues 里（使用 `gh` CLI）
- **GitLab**：issue 存放在仓库的 GitLab Issues 里（使用 [`glab`](https://gitlab.com/gitlab-org/cli) CLI）
- **本地 markdown**：issue 以文件形式存放在本仓库的 `.scratch/<feature>/` 下（适合个人项目或没有远程仓库的仓库）
- **其他**（Jira、Linear 等）：请用户用一段话描述工作流；技能会把它记录成自由格式的文字

把这个选择记录在 `docs/agents/issue-tracker.md` 里。GitHub 和 GitLab 模板带有一个“把 PR 作为请求入口”的开关，默认**关闭**。让它保持关闭，也不要主动提起它：想让外部 PR 进入 triage 队列的用户，以后可以自己在文件里打开这个开关。

GitHub 或 GitLab 跟踪器需要一个可访问的仓库。当用户选了其中之一，而没有任何 `git remote` 指向该主机时，先从他们那里拿到仓库 URL 并接好（必要时 `git init`，然后 `git remote add origin <url>`），再继续。当在这个目录下运行 `gh repo view` / `glab repo view` 能打印出该项目时，就算完成；如果做不到，就停下并告诉用户缺什么。

**B 节：triage 标签词汇。** 如果没有安装 `triage` 技能（探索阶段已经告诉过你），就整节跳过，因为没安装的技能不需要标签。

如果安装了，就只问一个问题：

> 你想保留默认的 triage 标签吗？（推荐：**是**）

默认值就是那五个规范角色，每个标签字符串与其角色名相同：`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`。回答**是**，就原样写入。只有当用户说否时——通常是因为他们的跟踪器已经在用别的名字（例如用 `bug:triage` 代替 `needs-triage`）——才收集覆盖映射，让 `triage` 使用已有的标签，而不是创建重复的。

**C 节：领域文档。** 默认采用**单上下文**（仓库根目录下一个 `GLOSSARY.md` + `docs/adr/`）。这适合几乎所有仓库；不用问，直接写。

只有当探索发现了 monorepo 迹象时，才提供**多上下文**（根目录下一个 `GLOSSARY-MAP.md`，指向各上下文自己的 `GLOSSARY.md`）。然后确认他们想要哪种布局。

### 3. 确认并编辑

给用户看一份草稿，内容包括：

- 将要加到被编辑的那个 `CLAUDE.md` / `AGENTS.md` 里的 `## Agent skills` 块（选择规则见第 4 步）
- `docs/agents/issue-tracker.md`、`docs/agents/domain.md` 和 `docs/agents/triage-labels.md` 的内容（最后那个只在安装了 `triage` 时才有）

写之前让他们先编辑。

### 4. 写入

**选择要编辑的文件：**

- 如果 `CLAUDE.md` 存在，就编辑它。
- 否则，如果 `AGENTS.md` 存在，就编辑它。
- 如果两者都不存在，就问用户要创建哪一个；不要替他们选。

`CLAUDE.md` 已存在时绝不创建 `AGENTS.md`（反过来也一样）；永远编辑已经存在的那个。

如果所选文件里已经存在 `## Agent skills` 块，就原地更新它的内容，而不是追加一个重复的。不要覆盖用户对周围各节的编辑。

这个块：

```markdown
## Agent skills

### Issue tracker

[用一句话总结 issue 跟踪在哪里]。见 `docs/agents/issue-tracker.md`。

### Triage labels

[用一句话总结标签词汇]。见 `docs/agents/triage-labels.md`。

### Domain docs

[用一句话总结布局：“single-context” 或 “multi-context”]。见 `docs/agents/domain.md`。
```

只有当安装了 `triage` 且 B 节运行过时，才包含 `### Triage labels` 子块并写入 `docs/agents/triage-labels.md`。否则两者都省略。

当 B 节是在 GitHub 或 GitLab 上运行时，创建跟踪器缺少的每一个已配置标签（`gh label create` / `glab label create`）。

然后以本技能文件夹里的种子模板为起点，写入各个文档文件：

- [issue-tracker-github.md](./issue-tracker-github.md)：GitHub issue 跟踪器
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md)：GitLab issue 跟踪器
- [issue-tracker-local.md](./issue-tracker-local.md)：本地 markdown issue 跟踪器
- [triage-labels.md](./triage-labels.md)：标签映射（仅在安装了 `triage` 时）
- [domain.md](./domain.md)：领域文档的消费者规则 + 布局

对于“其他”issue 跟踪器，根据用户的描述从零撰写 `docs/agents/issue-tracker.md`。

### 5. 完成

告诉用户设置已完成，以及现在哪些工程技能会从这些文件读取。提一下他们以后可以直接编辑 `docs/agents/*.md`；只有当他们想更换 issue 跟踪器或从头再来时，才需要重新运行本技能。
