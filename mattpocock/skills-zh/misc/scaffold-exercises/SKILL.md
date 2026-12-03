---
name: scaffold-exercises
description: 创建能通过 lint 的练习目录结构，包含章节、题目、解答和讲解文。当用户想搭建练习、创建练习桩文件，或设置新的课程章节时使用。
---

# 搭建练习骨架

创建能通过 `pnpm ai-hero-cli internal lint` 的练习目录结构，然后用 `git commit` 提交。

## 目录命名

- **章节**：`exercises/` 内的 `XX-section-name/`（例如 `01-retrieval-skill-building`）
- **练习**：章节内的 `XX.YY-exercise-name/`（例如 `01.03-retrieval-with-bm25`）
- 章节编号 = `XX`，练习编号 = `XX.YY`
- 名称采用 kebab-case（小写字母加连字符）

## 练习变体

每个练习至少需要下列子文件夹之一：

- `problem/` - 带有 TODO 的学生工作区
- `solution/` - 参考实现
- `explainer/` - 概念性材料，没有 TODO

打桩时，除非计划另有指定，默认使用 `explainer/`。

## 必需的文件

每个子文件夹（`problem/`、`solution/`、`explainer/`）都需要一个 `readme.md`，它要：

- **非空**（必须有真实内容，哪怕只有一行标题也行）
- 没有坏掉的链接

打桩时，创建一个带有标题和描述的最小 readme：

```md
# 练习标题

这里写描述
```

如果子文件夹里有代码，它还需要一个 `main.ts`（多于 1 行）。但对于桩文件，只有 readme 的练习也可以。

## 工作流

1. **解析计划** - 提取章节名、练习名和变体类型
2. **创建目录** - 对每个路径执行 `mkdir -p`
3. **创建 readme 桩文件** - 每个变体文件夹一个带标题的 `readme.md`
4. **运行 lint** - 用 `pnpm ai-hero-cli internal lint` 校验
5. **修正所有错误** - 反复迭代直到 lint 通过

## Lint 规则摘要

linter（`pnpm ai-hero-cli internal lint`）会检查：

- 每个练习都有子文件夹（`problem/`、`solution/`、`explainer/`）
- `problem/`、`explainer/` 或 `explainer.1/` 至少存在一个
- 主要子文件夹中存在 `readme.md` 且非空
- 没有 `.gitkeep` 文件
- 没有 `speaker-notes.md` 文件
- readme 中没有坏掉的链接
- readme 中没有 `pnpm run exercise` 命令
- 每个子文件夹都需要 `main.ts`，除非它只有 readme

## 移动/重命名练习

给练习重新编号或移动练习时：

1. 用 `git mv`（而不是 `mv`）重命名目录 - 保留 git 历史
2. 更新数字前缀以保持顺序
3. 移动之后重新运行 lint

示例：

```bash
git mv exercises/01-retrieval/01.03-embeddings exercises/01-retrieval/01.04-embeddings
```

## 示例：根据计划打桩

给定这样一份计划：

```
第 05 章：记忆技能构建
- 05.01 记忆简介
- 05.02 短期记忆（explainer + problem + solution）
- 05.03 长期记忆
```

创建：

```bash
mkdir -p exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer
mkdir -p exercises/05-memory-skill-building/05.02-short-term-memory/{explainer,problem,solution}
mkdir -p exercises/05-memory-skill-building/05.03-long-term-memory/explainer
```

然后创建 readme 桩文件：

```
exercises/05-memory-skill-building/05.01-introduction-to-memory/explainer/readme.md -> "# 记忆简介"
exercises/05-memory-skill-building/05.02-short-term-memory/explainer/readme.md -> "# 短期记忆"
exercises/05-memory-skill-building/05.02-short-term-memory/problem/readme.md -> "# 短期记忆"
exercises/05-memory-skill-building/05.02-short-term-memory/solution/readme.md -> "# 短期记忆"
exercises/05-memory-skill-building/05.03-long-term-memory/explainer/readme.md -> "# 长期记忆"
```
