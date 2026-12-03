# Gemini CLI 工具映射

技能用动作来表述（“派发一个子 agent”“创建一个 todo”“读一个文件”）。在 Gemini CLI 上，这些动作对应到下面的工具。

| 技能请求的动作 | Gemini CLI 中的对应物 |
|----------------------|----------------------|
| 读一个文件 | `read_file` |
| 一次读多个文件 | `read_many_files` |
| 创建新文件 | `write_file` |
| 编辑文件 | `replace` |
| 运行 shell 命令 | `run_shell_command` |
| 搜索文件内容 | `grep_search` |
| 按名称查找文件 | `glob` |
| 列出文件和子目录 | `list_directory` |
| 抓取一个 URL | `web_fetch` |
| 搜索网络 | `google_web_search` |
| 调用一个技能 | `activate_skill` |
| 派发一个子 agent（`Subagent (general-purpose):` 模板） | `invoke_agent`，配 `agent_name: "generalist"`（也可以通过 `@generalist` 聊天语法调用——见[子 agent 支持](#子-agent-支持)） |
| 多个并行派发 | 在同一个回复中多次调用 `invoke_agent` |
| 任务跟踪（“创建一个 todo”“标记完成”） | `write_todos`（状态：pending、in_progress、completed、cancelled、blocked） |

## 指令文件

当技能提到“你的指令文件”时，在 Gemini CLI 上它就是 **`GEMINI.md`**。Gemini CLI 按层级加载 `GEMINI.md`：全局的位于 `~/.gemini/GEMINI.md`，项目级的位于工作区目录及其各级上级目录，以及当工具访问某些子目录中的文件时，那些子目录里的 `GEMINI.md`。

## 个人技能目录

用户级的技能位于 **`~/.gemini/skills/`**，**`~/.agents/skills/`** 是它的跨运行时别名（与 Codex 和 Copilot CLI 共享）。当两个目录在同一作用域下都存在时，`.agents/skills/` 优先。每个技能是一个子目录，其中包含一个 `SKILL.md`（带有 `name` 和 `description` frontmatter）。

## 子 agent 支持

Gemini CLI 通过 `invoke_agent` 工具派发子 agent，该工具接受 `agent_name` 和 `prompt` 两个参数。同样的派发也以聊天语法快捷方式的形式提供：输入 `@generalist <prompt>` 等价于以 `agent_name: "generalist"` 调用 `invoke_agent`。内置的 agent 名包括 `generalist`、`cli_help`、`codebase_investigator`，以及（在启用了浏览器工具时）`browser_agent`。

技能用 `Subagent (general-purpose):` 来派发，要么引用一个提示词模板文件（例如 `superpowers:subagent-driven-development` 的 `./implementer-prompt.md`），要么直接给出一段内联提示词。在 Gemini CLI 上：

| 技能的派发形式 | Gemini CLI 中的对应物 |
|---------------------|----------------------|
| 引用某个 `*-prompt.md` 模板（implementer、task-reviewer、code-reviewer 等） | 填好模板，然后以 `agent_name: "generalist"` 调用 `invoke_agent`，传入填好的提示词 |
| 引用 `superpowers:requesting-code-review` 的 `./code-reviewer.md` | 以 `agent_name: "generalist"` 调用 `invoke_agent`，传入填好的评审模板 |
| 内联提示词（没有引用模板） | 以 `agent_name: "generalist"` 调用 `invoke_agent`，传入你的内联提示词 |

### 填写提示词

技能提供的提示词模板带有占位符，例如 `{WHAT_WAS_IMPLEMENTED}` 或 `[FULL TEXT of task]`。在把完整提示词传给 `invoke_agent` 之前，先填好所有占位符。提示词模板本身就包含 agent 的角色、评审标准和期望的输出格式——子 agent 会照着它执行。

### 并行派发

Gemini CLI 支持并行派发子 agent。在同一个回复中发出多次 `invoke_agent` 调用（或在一条提示词中多次调用 `@generalist`），以并行运行各自独立的子 agent 工作。有依赖关系的任务保持串行，但不要仅仅为了保留一份更简单的历史记录，就把相互独立的子 agent 任务串行化。

## Gemini CLI 的其他工具

这些工具是 Gemini CLI 独有的：

| 工具 | 用途 |
|------|---------|
| `save_memory`（旧式） | 在 `experimental.memoryV2 = false` 时跨会话持久保存事实 |
| `get_internal_docs` | 查阅 Gemini CLI 自带的文档 |
| `ask_user` | 向用户提出结构化的问题（文本 / 单选 / 多选） |
| `enter_plan_mode` / `exit_plan_mode` | 进入和退出只读的计划模式 |
| `update_topic` | 更新当前对话的主题 / 战略意图元数据 |
| `complete_task` | 表明某个 Gemini 子 agent 已完成，并把它的结果返回给父 agent |
| `tracker_create_task`、`tracker_update_task`、`tracker_get_task`、`tracker_list_tasks`、`tracker_add_dependency`、`tracker_visualize` | 功能丰富的任务跟踪器，支持依赖和可视化 |
| `read_mcp_resource`、`list_mcp_resources` | 访问 MCP 资源 |
