---
name: finishing-a-development-branch
description: 当实现已完成、所有测试都通过，而你需要决定如何集成这项工作时使用
---

# 收尾开发分支

## 概述

**核心原则：** 验证测试 → 探测环境 → 呈现选项 → 执行选择 → 清理。

**开始时宣布：**“我正在使用 finishing-a-development-branch 技能来完成这项工作。”

## 第 1 步：验证测试

运行项目完整的测试套件（`npm test` / `cargo test` / `pytest` / `go test ./...`）。

**如果测试失败**，报告失败并停下——菜单要等套件变绿之后才出现：

```
测试失败（<N> 个失败）。完成之前必须修复：

[展示失败]
```

**如果测试通过：** 继续第 2 步。

## 第 2 步：探测环境

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
# 现在就捕获，趁你还在工作区里——第 5 步会切换目录，
# 而之后的清理（第 6 步）需要这个值
WORKTREE_PATH=$(git rev-parse --show-toplevel)
```

这决定了显示哪个菜单，以及清理如何进行：

| 状态 | 菜单 | 清理 |
|-------|------|---------|
| `GIT_DIR == GIT_COMMON`（普通仓库） | 标准的 3 个选项 | 没有需要清理的 worktree |
| `GIT_DIR != GIT_COMMON`，具名分支 | 标准的 3 个选项 | 按来源决定（见第 6 步） |
| `GIT_DIR != GIT_COMMON`，游离的 HEAD | 精简的 2 个选项（没有合并） | 由外部管理——留在原地 |

## 第 3 步：确定基础分支

基础分支就是这项工作从哪里分出来的那个分支——它通常在计划里、
对话里，或者分支的上游里有写明。如果还不知道，就问：
“这个分支是从 <your best guess> 分出来的——对吗？”
合并之前先确认：合并到错误的基础分支上，撤销起来代价很高。

## 第 4 步：呈现选项

**普通仓库和具名分支的 worktree——原样呈现这 3 个选项：**

```
实现已完成。你想怎么做？

1. 在本地合并回 <base-branch>
2. 推送并创建 Pull Request
3. 保持分支原样（我稍后自己处理）

选哪个？
```

**游离的 HEAD——原样呈现这 2 个选项：**

```
实现已完成。你现在处于游离的 HEAD 上（由外部管理的工作区）。

1. 作为新分支推送并创建 Pull Request
2. 保持原样（我稍后自己处理）

选哪个？
```

原样呈现菜单——简洁，每个选项都来自上面的列表。
丢弃这项工作，只在你的人类伙伴明确要求时才发生
（见下文的“如果你的人类伙伴要求丢弃这项工作”）。
等他们回答；
集成与否的决定是他们的。

## 第 5 步：执行选择

### 选项 1：在本地合并

```bash
# 取得主仓库的根目录，以保证 CWD 安全
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"

# 先合并——确认成功之后才删除任何东西
git checkout <base-branch>
git pull
git merge <feature-branch>

# 在合并后的结果上验证测试
<test command>
```

如果测试在合并后的结果上失败了：停下，让 worktree 和分支保持原样，
然后调查——什么都还没有推送，
所以这次合并是本地的、可以恢复的。

合并后的结果一旦变绿：清理 worktree（第 6 步），
然后删除分支：

```bash
git branch -d <feature-branch>
```

### 选项 2：推送并创建 PR

```bash
git push -u origin <feature-branch>
# 从游离的 HEAD 出发时，给远程上的新分支命名：
# git push origin HEAD:refs/heads/<new-branch>
```

然后用代码托管平台的工具针对 <base-branch> 创建 pull/merge request——
有 CLI 就用它的 CLI，或者用大多数托管平台在你推送时打印的创建 URL——
如果仓库有 PR 模板和约定，就遵循它们，
并把 URL 报告给你的人类伙伴。

保留 worktree——你的人类伙伴要在那里根据 PR 反复修改。

### 选项 3：保持原样

报告：“保持分支 <name> 不变。worktree 保留在 <path>。”

### 如果你的人类伙伴要求丢弃这项工作

这条路只作为对“把这项工作扔掉”这一明确请求的回应而存在。
先确认：

```
这将永久删除：
- 分支 <name>
- 所有提交：<commit-list>
- 位于 <path> 的 worktree

输入 'discard' 以确认。
```

等待那个确切的确认。等它到来时：

```bash
MAIN_ROOT=$(git -C "$(git rev-parse --git-common-dir)/.." rev-parse --show-toplevel)
cd "$MAIN_ROOT"
```

然后清理 worktree（第 6 步），并强制删除分支：

```bash
git branch -D <feature-branch>
```

## 第 6 步：清理工作区

**在选项 1 和已确认的丢弃这两种情况下运行。** 选项 2 和 3 始终保留 worktree。
这两个调用方都已经把目录切换到了主仓库的根目录——
移除 worktree 必须在 worktree 之外运行——
并且使用的都是在第 2 步捕获的 `GIT_DIR`/`GIT_COMMON`/`WORKTREE_PATH` 值，
也就是切换目录之前的值。

**如果 `GIT_DIR == GIT_COMMON`：** 普通仓库，没有需要清理的 worktree。完成。

**如果 `WORKTREE_PATH` 在 `.worktrees/` 或 `worktrees/` 之下：** 这个 worktree 是 Superpowers
创建的——清理由我们负责：

```bash
git worktree remove "$WORKTREE_PATH"
git worktree prune  # 自愈：清理任何过时的注册信息
```

**如果移除被拒绝**（`contains modified or untracked files`）：
这个 worktree 里有一些在别处并不存在的文件——未提交的计划、笔记或草稿。
绝不要自作主张地使用 `--force`。
把你的人类伙伴可能失去的东西展示给他们看，然后问：

```bash
git -C "$WORKTREE_PATH" status --porcelain -uall
```

```
worktree 移除被拒绝——这些文件从未被提交过：

<file list>

1. 清理之前把它们提交到 <branch>
2. 把它们移到 <main repo root> 里
3. 删除它们（无法恢复）

选哪个？
```

执行所选的做法，然后移除 worktree。

**否则：** 这个工作区归宿主环境所有——把它留在原地。
如果你的平台提供了退出工作区的工具，就用它。

## 速查

| 选项 | 合并 | 推送 | 保留 worktree | 清理分支 |
|--------|-------|------|---------------|----------------|
| 1. 在本地合并 | 是 | - | - | 是 |
| 2. 创建 PR | - | 是 | 是 | - |
| 3. 保持原样 | - | - | 是 | - |
| 丢弃（仅在明确要求时） | - | - | - | 是（强制） |

## 常见的自我辩解

| 借口 | 实际情况 |
|--------|---------|
| “这次会话早些时候测试通过过了” | 在你即将集成的那棵代码树上运行测试套件。一次绿色的运行只证明了它跑过的那棵树。 |
| “他们显然是想合并” | 集成是你的人类伙伴的决定。呈现菜单，然后等。 |
| “他们看起来已经不要这个功能了——我来提议把它丢弃吧” | 菜单照写出来的样子就已经完整了。丢弃只在你的人类伙伴明明白白提出要求时才发生。 |
| “‘对，把它处理掉’就算确认了” | 只有亲手输入的 `discard` 这个词才能授权删除。 |
| “PR 已经提了，所以这个 worktree 现在是杂物了” | PR 的反馈是在那个 worktree 里修的。在工作落地之前，它一直留着。 |
| “另一个 worktree 看起来已经过时了——我顺手也清了吧” | 只清理 `.worktrees/` 或 `worktrees/` 之下的 worktree。其余一切都归宿主所有。 |
| “移除被拒绝了——用 `--force` 只是把清理做完而已” | 被拒绝意味着有些文件只存在于那个 worktree 里。`--force` 会永久地毁掉它们。展示给你的人类伙伴看，然后问。 |
| “合并后的结果失败，多半是不稳定测试” | 合并后的结果失败会让一切停下。在你调查期间，分支和 worktree 都保持不动。 |
| “基础分支显然是 main” | 确认分叉点，或者发问。合并到错误的基础分支上，撤销起来代价很高。 |
| “推送被拒绝了——强推就能解决” | 推送被拒绝意味着远程有了新的变动。调查；只在你的人类伙伴明确要求时才强推。 |
