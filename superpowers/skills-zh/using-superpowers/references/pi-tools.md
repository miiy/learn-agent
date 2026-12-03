# Pi 工具映射

技能用动作来表述（“派发一个子 agent”“创建一个 todo”“读一个文件”）。在 Pi 上，这些动作对应到下面的工具。

| 技能请求的动作 | Pi 中的对应物 |
| --- | --- |
| 派发一个子 agent（`Subagent (general-purpose):` 模板） | 如果可用，使用已安装的子 agent 工具，例如 `pi-subagents` 提供的 `subagent` |
| 任务跟踪（“创建一个 todo”“标记完成”） | 如果可用，使用已安装的 todo/任务工具，否则在计划或 `TODO.md` 里跟踪任务 |

## 子 agent

Pi 核心不自带标准的子 agent 工具。`pi-subagents` 包是一个很不错的可选搭档，它提供一个 `subagent` 工具，支持单 agent、链式、并行、异步、分叉上下文以及恢复/查看状态这些工作流。如果没有可用的子 agent 工具，不要凭空捏造 `Task` 调用；在当前会话里串行执行，或者说明可选的子 agent 能力没有安装。

## 任务列表

Pi 核心不自带标准的任务列表工具。如果安装了 todo/任务扩展，就使用它文档里写的工具。否则用 Superpowers 的计划文件、Markdown 检查清单，或者仓库本地的 `TODO.md` 来跟踪任务。较旧的 Superpowers 文档可能会提到 `TodoWrite`；把它当作上面说的任务跟踪动作。
