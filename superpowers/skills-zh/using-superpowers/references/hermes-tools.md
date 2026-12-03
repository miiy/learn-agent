# Hermes Agent 工具映射

技能用动作来表述（“派发一个子 agent”“创建一个 todo”“读一个文件”）。在 Hermes Agent 上，这些动作对应到下面的工具。

## 工具

| 技能请求的动作 | Hermes 工具 |
|---|---|
| 读一个文件 | `read_file` |
| 创建新文件 | `write_file` |
| 编辑文件（定点补丁） | `patch` |
| 运行 shell 命令 | `terminal` |
| 搜索文件内容 | `search_files` |
| 按名称查找文件 | `terminal` 配 `find` |
| 抓取一个 URL / 读一个网页 | `web_extract(urls=[...])` |
| 搜索网络 | `web_search(query=...)` |
| 派发一个子 agent | `delegate_task(goal=..., context=..., toolsets=[...], role="leaf")` |
| 任务跟踪 | `todo` 工具 |
| 调用一个技能 | `skill_view("skill-name")` |

## 指令文件

当技能提到“你的指令文件”时，在 Hermes Agent 上，它是项目目录里的 **`AGENTS.md`**，或者全局的 **`SOUL.md`**（位于 `~/.hermes/SOUL.md`）。

## 调用技能

Hermes Agent 有一个 `skills` 工具集，其中包含 `skill_view` 和 `skills_list` 工具。
要调用 superpowers 技能，使用：

```
skill_view("brainstorming")
skill_view("test-driven-development")
```

如果 `skill_view` 找不到某个 superpowers 技能（在插件完成注册之前，它可能不会出现在
目录里），就退回到直接读取 SKILL.md：

```
read_file(path="~/.hermes/plugins/superpowers/skills/<skill-name>/SKILL.md")
```

这个退路与其他没有原生技能加载功能的 harness 所用的机制相同。

## 子 agent 派发

使用 `delegate_task` 为并行或串行的工作流派生相互隔离的子 agent：

```
delegate_task(goal="...", context="...", toolsets=[...], role="leaf")
```

如果 `delegate_task` 不可用，就在当前会话里直接做这项工作，而不是凭空捏造工具调用。

## 任务跟踪

在会话内用 `todo` 工具跟踪任务。多 agent 的任务看板，如果可用就用 `hermes kanban` CLI。把旧文档里的 `TodoWrite` 当作这里的任务跟踪动作。
