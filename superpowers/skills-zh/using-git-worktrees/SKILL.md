---
name: using-git-worktrees
description: 在开始需要与当前工作区隔离的功能开发时，或在执行实现计划之前使用——通过原生工具或 git worktree 兜底，确保存在一个隔离的工作区
---

# 使用 Git Worktree

## 概述

确保工作发生在一个隔离的工作区里。优先使用你平台原生的 worktree 工具。只有在没有原生工具可用时，才退回到手工的 git worktree。

**核心原则：** 先探测已有的隔离。然后用原生工具。再退回到 git。永远不要和 harness 较劲。

**开始时宣布：**“我正在使用 using-git-worktrees 技能来搭建一个隔离的工作区。”

## 第 0 步：探测已有的隔离

**在创建任何东西之前，先检查你是否已经身处一个隔离的工作区。**

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

**子模块守卫：** 在 git 子模块内部，`GIT_DIR != GIT_COMMON` 同样成立。在下结论说“已经在 worktree 里”之前，先核实你不在子模块里：

```bash
# 如果它返回一个路径，你就在子模块里，而不是在 worktree 里——当作普通仓库处理
git rev-parse --show-superproject-working-tree 2>/dev/null
```

**如果 `GIT_DIR != GIT_COMMON`（而且不在子模块里）：** 你已经在一个链接的 worktree 里了。跳到第 2 步（项目设置）。**不要**再创建一个 worktree。

报告时带上分支状态：
- 在某个分支上：“已经身处隔离的工作区 `<path>`，位于分支 `<name>` 上。”
- 游离的 HEAD：“已经身处隔离的工作区 `<path>`（游离的 HEAD，由外部管理）。收尾时需要创建分支。”

**如果 `GIT_DIR == GIT_COMMON`（或者在子模块里）：** 你身处一个普通仓库的检出中。

用户是否已经在你的指令里表明了他们对 worktree 的偏好？如果没有，在创建 worktree 之前先征得同意：

> “要我搭一个隔离的 worktree 吗？它能保护你当前的分支不受改动影响。”

对于任何已经声明的偏好，照做，不必再问。如果用户不同意，就在原地工作，并跳到第 2 步。

## 第 1 步：创建隔离的工作区

**你有两种机制。按这个顺序尝试。**

### 1a. 原生 worktree 工具（首选）

用户已经要求有一个隔离的工作区（第 0 步的同意）。你是不是已经有创建 worktree 的办法？它可能是一个名字类似 `EnterWorktree`、`WorktreeCreate` 的工具，一条 `/worktree` 命令，或者一个 `--worktree` 标志。如果有，就用它，并跳到第 2 步。

原生工具会自动处理目录的放置、分支的创建和清理。在有原生工具的情况下使用 `git worktree add`，会制造出你的 harness 看不见也管不了的幽灵状态。

只有在没有原生 worktree 工具可用时，才进入第 1b 步。

### 1b. Git worktree 兜底

**只有在第 1a 步不适用时才使用这一步**——你手头没有原生 worktree 工具。用 git 手工创建一个 worktree。

#### 选择目录

遵循这个优先级顺序。用户明确的偏好永远优先于观察到的文件系统状态。

1. **检查你的指令里有没有声明过 worktree 目录的偏好。** 如果用户已经指定了，就直接用，不必再问。

2. **检查是否已有项目本地的 worktree 目录：**
   ```bash
   ls -d .worktrees 2>/dev/null     # 首选（隐藏）
   ls -d worktrees 2>/dev/null      # 备选
   ```
   如果找到了，就用它。如果两个都存在，`.worktrees` 优先。

3. **如果没有其他可用的指引**，默认用项目根目录下的 `.worktrees/`。

#### 安全核实（仅限项目本地的目录）

**在创建 worktree 之前必须核实该目录已被忽略：**

```bash
git check-ignore -q .worktrees 2>/dev/null || git check-ignore -q worktrees 2>/dev/null
```

**如果没有被忽略：** 加到 .gitignore 里，提交这个改动，然后继续。

**为什么这很关键：** 防止不小心把 worktree 的内容提交进仓库。

#### 创建 worktree

```bash
# 根据所选位置确定路径
path="$LOCATION/$BRANCH_NAME"

git worktree add "$path" -b "$BRANCH_NAME"
cd "$path"
```

**沙箱兜底：** 如果 `git worktree add` 因为权限错误（沙箱拒绝）而失败，告诉用户沙箱阻止了 worktree 的创建，你改为在当前目录里工作。然后在原地运行项目设置和基线测试。

## 第 2 步：项目设置

自动探测并运行相应的设置：

```bash
# Node.js
if [ -f package.json ]; then npm install; fi

# Rust
if [ -f Cargo.toml ]; then cargo build; fi

# Python
if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
if [ -f pyproject.toml ]; then poetry install; fi

# Go
if [ -f go.mod ]; then go mod download; fi
```

## 第 3 步：验证基线是干净的

运行测试，确保工作区从一开始就是干净的：

```bash
# 使用适合该项目的命令
npm test / cargo test / pytest / go test ./...
```

**如果测试失败：** 报告失败，问一下是继续还是调查。

**如果测试通过：** 报告已就绪。

### 报告

```
worktree 已就绪，位于 <full-path>
测试通过（<N> 个测试，0 个失败）
可以开始实现 <feature-name> 了
```

## 速查

| 情况 | 做法 |
|-----------|--------|
| 已经在链接的 worktree 里 | 跳过创建（第 0 步） |
| 在子模块里 | 当作普通仓库处理（第 0 步的守卫） |
| 有原生 worktree 工具可用 | 用它（第 1a 步） |
| 没有原生工具 | Git worktree 兜底（第 1b 步） |
| 存在 `.worktrees/` | 用它（核实已被忽略） |
| 存在 `worktrees/` | 用它（核实已被忽略） |
| 两个都存在 | 用 `.worktrees/` |
| 两个都不存在 | 查指令文件，然后默认用 `.worktrees/` |
| 目录没有被忽略 | 加到 .gitignore 并提交 |
| 创建时报权限错误 | 沙箱兜底，在原地工作 |
| 基线测试失败 | 报告失败并询问 |
| 没有 package.json/Cargo.toml | 跳过依赖安装 |

## 常见的自我辩解

| 借口 | 实际情况 |
|--------|---------|
| “我显然不在 worktree 里——不用检查了” | 运行第 0 步。harness 创建的隔离和子模块都会骗过肉眼；探测命令才能把它定下来。 |
| “`git worktree add` 比找原生工具更快” | 原生工具（例如 `EnterWorktree`）负责目录放置、分支和清理。绕过它是头号错误——它会制造出你的 harness 看不见也管不了的幽灵状态。 |
| “worktree 目录肯定已经被忽略了” | 运行 `git check-ignore`。一个没被忽略的 worktree 目录会把整棵树提交进仓库。 |
| “目录叫什么名字都行” | 明确的指令优先于已有的项目本地目录，后者又优先于默认的 `.worktrees/`。 |
| “工作区是新的——基线测试可以等一等” | 一条脏的基线会让之后的每一次失败都变得含糊。现在就运行测试；带着失败继续往下走，要由你的人类伙伴来决定。 |
