# Muse 工具映射

技能用动作来表述（“派发一个子 agent”“创建一个 todo”“读一个文件”）。在 Muse 上，这些动作对应到下面的工具。

| 技能请求的动作 | Muse 中的对应物 |
|----------------------|----------------|
| 读一个文件 | `read_file` |
| 读多个文件 | `read_file`（调用多次）或 `search` |
| 创建新文件 | `write_file` |
| 编辑文件 | `edit_file` |
| 运行 shell 命令 | `bash` |
| 搜索文件内容 | `search` |
| 按名称查找文件 | `search` 配 `glob` |
| 抓取一个 URL | `web_fetch` |
| 搜索网络 | `web_search` |
| 调用一个技能 | 用 `read_file` 读 `skills/<name>/SKILL.md`，或用原生的技能工具 |
| 派发一个子 agent（`Subagent (general-purpose):` 模板） | `subagent_spawn`，需要先填写提示词 |
| 任务跟踪（“创建一个 todo”“标记完成”） | `write_todos` 或用 `bash` 维护任务文件 |
| 向用户提一个问题 | `request_user_input` |

## 指令文件

当技能提到“你的指令文件”时，在 Muse 上它是项目根目录里的 **`CLAUDE.md`** 或 **`AGENTS.md`**。在做了配置的地方，Muse 会按层级加载它们。

## 技能调用

Muse 通过 `muse skills` 原生支持技能。要调用 Superpowers 技能，读它的 `SKILL.md` 并照着指令执行。引导技能（`using-superpowers`）会在 `SessionStart` 时经由插件钩子自动注入——你已经在遵循它了，不要重新加载。

## 子 agent 派发

使用 `subagent_spawn` 把工作委派给相互隔离的子 agent。派发之前先填好提示词模板（例如 `implementer-prompt.md`、`task-reviewer-prompt.md`）。如果没有可用的子 agent 工具，就在当前会话里直接做这项工作，而不是凭空捏造工具调用。

## 任务跟踪

用 `write_todos` 跟踪检查清单。技能检查清单的每一项创建一个 todo，随着推进把它们标记为 in_progress/completed。如果 `write_todos` 不可用，就通过 `write_file`/`edit_file` 维护一个 markdown 任务文件。
