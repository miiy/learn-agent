# Antigravity CLI（`agy`）工具映射

技能用动作来表述（“派发一个子 agent”“创建一个 todo”“读一个文件”）。在 Antigravity CLI（`agy`）上，这些动作对应到下面的工具。

| 技能请求的动作 | Antigravity CLI 中的对应物 |
|----------------------|----------------------|
| 派发一个子 agent（`Subagent (general-purpose):` 模板） | `invoke_subagent`，配一个内置的 `TypeName`——`self` 用于需要全部能力的工作，`research` 用于只读 |
| 任务跟踪（“创建一个 todo”“标记完成”） | 一个**任务工件**——用 `write_to_file`，配 `IsArtifact: true` 和 `ArtifactType: "task"`（见[任务跟踪](#任务跟踪)）。**不是** `manage_task`，它管理的是后台进程。 |

## 任务跟踪

Antigravity **没有 todo 工具**（`manage_task` 管理的是后台进程
——`list`/`kill`/`status`/`send_input`——它*不是*检查清单）。当技能
要求创建 todo 列表或跟踪任务时，维护一个**任务工件**：一份
markdown 检查清单，用 `write_to_file` 保存（`IsArtifact: true`、
`ArtifactMetadata.ArtifactType: "task"`），并随着推进用 `replace_file_content` /
`multi_replace_file_content` 编辑它。

开始任何多步骤任务时，先创建任务工件，列出你计划中的每一步。
每完成一步，就编辑该工件把它标记为完成（`- [x]`）。
如果计划变了，就更新检查清单。让它保持最新——关于还剩
什么没做，它就是事实来源；一旦对话变长了，在开始每一步之前
都重新读一遍它。
