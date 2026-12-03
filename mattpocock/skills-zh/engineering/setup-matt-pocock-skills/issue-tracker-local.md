# Issue 跟踪器：本地 Markdown

本仓库的 issue 和规格以 markdown 文件的形式存放在 `.scratch/` 中。

## 约定

- 每个功能一个目录：`.scratch/<feature-slug>/`
- 规格是 `.scratch/<feature-slug>/spec.md`
- 实现 issue 是每张工单一个文件，位于 `.scratch/<feature-slug>/issues/<NN>-<slug>.md`，从 `01` 开始编号，绝不用单个合并的工单文件
- triage 状态记录为每个 issue 文件顶部附近的一行 `Status:`（角色字符串见 `triage-labels.md`）
- 评论和对话历史追加到文件底部 `## Comments` 标题之下

## 当某个技能说“发布到 issue 跟踪器”时

在 `.scratch/<feature-slug>/` 下创建一个新文件（必要时创建该目录）。

## 当某个技能说“取回相关工单”时

读取被引用路径上的文件。用户通常会直接传入路径或 issue 编号。

## 探路操作

供 `/wayfinder` 使用。**地图**是一个文件，每张工单对应一个**子**文件。

- **地图**：`.scratch/<effort>/map.md`（正文包含备注/迄今决定/迷雾）。
- **子工单**：`.scratch/<effort>/issues/NN-<slug>.md`，从 `01` 开始编号，正文里是问题。一行 `Type:` 记录工单类型（`research`/`prototype`/`grilling`/`task`）；一行 `Status:` 记录 `claimed`/`resolved`。
- **阻塞**：顶部附近的一行 `Blocked by: NN, NN`。当它列出的每个文件都是 `resolved` 时，工单就是已解除阻塞的。
- **前沿**：扫描 `.scratch/<effort>/issues/`，找出未关闭、已解除阻塞且未被认领的文件；编号最小的胜出。
- **认领**：在做任何工作之前设置 `Status: claimed` 并保存。
- **解决**：在 `## Answer` 标题下追加答案，设置 `Status: resolved`，然后向 `map.md` 中地图的迄今决定追加一个上下文指针（要点 + 链接）。
