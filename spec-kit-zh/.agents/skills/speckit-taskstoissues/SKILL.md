---
name: "speckit-taskstoissues"
description: "已弃用：基于可用的设计产物，将该功能的现有任务清单转换为可执行的、按依赖排序的 GitHub issue。"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/taskstoissues.md"
---


## 弃用通知

你**必须先展示下面这条简短警告**，把它作为本命令的第一步，且位于下文的「用户输入」和「执行前检查」两节之前：

> ⚠️ `$speckit-taskstoissues` 已弃用，并将在未来的某个次版本发布中移除。请改用随包提供的 `github` 扩展：先运行 `specify extension add github`，然后调用 `$speckit-github-taskstoissues`。

继续执行既有工作流，不做任何改动。不要自动安装或启用该扩展，不要停下来，也不要运行替代命令。

## 用户输入

```text
$ARGUMENTS
```

在继续之前，你**必须**考虑用户输入（若不为空）。

## 执行前检查

**检查扩展钩子（在任务清单转 issue 之前）**：
- 检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取该文件，并在 `hooks.before_taskstoissues` 键下查找条目。
- 如果该 YAML 无法解析或内容无效，不要静默跳过：告知用户无法读取 `.specify/extensions.yml`（附上解析器错误），并且没有检查任何钩子，包括其中注册的任何强制钩子（`optional: false`），然后正常继续。
- 过滤掉 `enabled` 明确为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为已启用。
- 对于每个保留下来的钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或者该字段为 null/空，则将该钩子视为可执行
  - 如果钩子定义了非空的 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现处理
- 由钩子命令名构造命令调用时，把点号（`.`）替换为连字符（`-`）。例如：`speckit.git.commit` → `$speckit-git-commit`。
- 对于每个可执行的钩子，根据其 `optional` 标志输出以下内容：
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选前置钩子**：{extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    执行方式：`/{command}`
    ```
  - **强制钩子**（`optional: false`）：
    ```
    ## 扩展钩子

    **自动前置钩子**：{extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}

    在继续执行提纲之前，等待该钩子命令返回结果。
    ```
    输出上面的块之后，你**必须**真正调用该钩子并等待其结束，然后再继续。调用方式与你在此智能体/会话中自行运行该命令的方式相同（实际调用方式可能与上面展示的字面 `{command}` 标识不同，例如运行在技能模式的智能体会以 `/skill:speckit-...` 或 `$speckit-...` 的方式运行它）。仅输出该块并不会真正执行钩子。
- 如果没有注册任何钩子，或 `.specify/extensions.yml` 不存在，则静默跳过。

## 执行提纲

1. 在仓库根目录运行 `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks`，并解析 FEATURE_DIR 和 AVAILABLE_DOCS 列表。所有路径必须是绝对路径。对于参数中的单引号（如 "I'm Groot"），使用转义语法：例如 'I'\''m Groot'（或尽可能改用双引号："I'm Groot"）。
1. **若存在**：加载 `.specify/memory/constitution.md`，获取项目原则与治理约束。
1. 从执行脚本的输出中提取 **tasks** 的路径。
1. 通过运行以下命令获取 Git 远程仓库地址：

```bash
git config --get remote.origin.url
```

> [!CAUTION]
> 只有当该远程地址是 GitHub URL 时，才可以继续后续步骤

1. **抓取已有 issue 以去重**：在创建任何内容之前，先根据 `tasks.md` 构建你将要处理的任务 ID 集合（每个 ID 是一个 `T` 后跟**至少**三位数字，例如 `T001` —— `$speckit-converge` 会用 `T{M+1:03d}` 分配新 ID，这是下限而非上限，因此一旦某文件中的任务超过 999 个，ID 就会是四位或更长）。然后使用 GitHub MCP 服务器的 `list_issues` 工具查找已经覆盖这些 ID 的 issue。不要传入 `state` 值，因为省略它会让该工具同时返回 open 和 closed 状态的 issue。请请求 `perPage: 100` 以减少调用次数；由于该工具使用基于游标的分页，请用 `after` 参数请求各页（使用上一次响应中的 `endCursor`）。对于每个 issue 标题，用任务 ID 模式 `\bT\d{3,}\b` 与之匹配（`{3,}` 接受四位及更长的 ID —— 若用 `\d{3}`，包含 `T1000` 的标题将完全匹配不上，因为末尾的 `\b` 无法落在两个数字之间，于是该任务既不会被去重也不会被创建，而你对此毫无察觉；单词边界仍能阻止 `ST001` 这样的词元被匹配，并强制消耗整段连续数字，从而使 `T100` 永远不会在 `T1000` 内部被匹配到；这也能识别写作 `T001 ...`、`T001: ...` 或 `[T001] ...` 的标题），当它匹配到你的某个任务 ID 时，把该 ID 标记为已有对应 issue。一旦所有任务 ID 都已匹配到，或者没有更多分页了，就立即停止翻页，这样在所有任务 ID 都已落实之后，你就不会继续抓取整个仓库的 issue 历史。这既能在 issue 历史庞大的仓库上限制调用次数，又能在 `tasks.md` 被重新生成或该技能被再次调用时防止重复创建。
1. 对于列表中的每个任务，使用 GitHub MCP 服务器在代表该 Git 远程地址的仓库中创建一个新 issue。`tasks.md` 中的任务行以 Markdown 复选框开头，因此先去掉前面的 `- [ ]`（以及任何 `[P]` / `[US#]` 标记），以还原任务 ID 及其描述。创建 issue 时使用单一规范标题，形式为 `T001: <description>`，即先写一次 ID，其后紧跟任务描述（例如，行 `- [ ] T001 Create project structure` 会变成标题 `T001: Create project structure`）。
   - **跳过**那些 ID 已存在于上一步所得已有 issue 集合中的任务，并对它们进行报告（例如：`T001 already has an issue, skipping`）。
   - 只为尚无匹配 issue 的任务创建 issue。

> [!CAUTION]
> 在任何情况下都绝不要在远程 URL 不匹配的仓库中创建 issue

## 执行后检查

**检查扩展钩子（在任务清单转 issue 之后）**：
检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取该文件，并在 `hooks.after_taskstoissues` 键下查找条目。
- 如果该 YAML 无法解析或内容无效，不要静默跳过：告知用户无法读取 `.specify/extensions.yml`（附上解析器错误），并且没有检查任何钩子，包括其中注册的任何强制钩子（`optional: false`），然后正常继续。
- 过滤掉 `enabled` 明确为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为已启用。
- 对于每个保留下来的钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或者该字段为 null/空，则将该钩子视为可执行
  - 如果钩子定义了非空的 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现处理
- 由钩子命令名构造命令调用时，把点号（`.`）替换为连字符（`-`）。例如：`speckit.git.commit` → `$speckit-git-commit`。
- 对于每个可执行的钩子，根据其 `optional` 标志输出以下内容：
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选钩子**：{extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    执行方式：`/{command}`
    ```
  - **强制钩子**（`optional: false`）：
    ```
    ## 扩展钩子

    **自动钩子**：{extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
    输出上面的块之后，你**必须**真正调用该钩子并等待其结束，然后再继续。调用方式与你在此智能体/会话中自行运行该命令的方式相同（实际调用方式可能与上面展示的字面 `{command}` 标识不同，例如运行在技能模式的智能体会以 `/skill:speckit-...` 或 `$speckit-...` 的方式运行它）。仅输出该块并不会真正执行钩子。
- 如果没有注册任何钩子，或 `.specify/extensions.yml` 不存在，则静默跳过。
