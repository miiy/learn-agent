---
name: "speckit-constitution"
description: "从交互式输入或提供的原则（principle）输入创建或更新项目章程（constitution）。"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/constitution.md"
---


## 用户输入

```text
$ARGUMENTS
```

在继续之前，你**必须**考虑用户输入（若不为空）。

## 范围守卫

本命令自身的工作仅限于更新项目章程本身。依赖的模板与命令会在运行时读取章程，此处不对它们做修改。

- 将用户输入的每一部分归类为章程内容，或归类为独立的、非治理性意图。
- 如果输入中包含功能实现、代码生成、重构、构建或部署请求，你**不得**执行它们。应将它们提取为延后处理的意图。
- 你**不得**创建、修改或删除应用源代码文件、功能路由、组件、测试、部署文件，或与章程工作流无关的其他产物。
- 如果无法确定某条指令是否属于章程内容，请在做出修改之前请求澄清。
- 完成章程更新后，为每个延后处理的意图提供一个 `Next Actions` 章节。列出原始意图，并建议合适的后续 Spec Kit 命令（例如 `$speckit-specify`），但不要实际调用它。
- 如果没有非治理性意图，则省略 `Next Actions` 章节。

## 执行前检查

**检查扩展钩子（在更新章程之前）**：
- 检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取它并查找 `hooks.before_constitution` 键下的条目
- 如果 YAML 无法解析或无效，不要静默跳过：告知用户 `.specify/extensions.yml` 无法读取（附上解析器错误），并且未检查任何钩子，包括其中注册的任何强制钩子（`optional: false`），然后正常继续
- 过滤掉 `enabled` 明确为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为已启用。
- 对于每个保留下来的钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或该字段为 null/空，则将该钩子视为可执行
  - 如果钩子定义了非空的 `condition`，则跳过该钩子，将条件求值留给 HookExecutor 实现处理
- 在根据钩子命令名构造命令调用时，将点号（`.`）替换为连字符（`-`）。例如，`speckit.git.commit` → `$speckit-git-commit`。
- 对于每个可执行钩子，根据其 `optional` 标志输出以下内容：
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选前置钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示词：{prompt}
    执行方式：`/{command}`
    ```
  - **强制钩子**（`optional: false`）：
    ```
    ## 扩展钩子

    **自动前置钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}

    在继续进入大纲之前，等待钩子命令的结果。
    ```
    输出上述代码块之后，你**必须**真正调用该钩子并等待其结束，然后才能继续。请按你在当前 agent/会话中运行命令的相同方式运行它（实际调用方式可能与上面显示的 `{command}` 字面标识不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 的方式运行）。仅输出该代码块并不会运行钩子。
- 如果没有注册任何钩子，或 `.specify/extensions.yml` 不存在，则静默跳过

## 大纲

你正在更新位于 `.specify/memory/constitution.md` 的项目章程。当前生效的章程脚手架（scaffold）会在命令执行时，通过 Spec Kit 预设/模板解析栈从 `constitution-template` 解析得到。

请遵循以下执行流程：

1. 在仓库根目录运行 `.specify/scripts/bash/resolve-template.sh constitution-template --json`，并将 `TEMPLATE_CONTENT` 解析为当前生效的模板。
   - 共享解析器会在核心模板兜底之前，依次应用项目覆盖、组合预设层与扩展层。
     它**必须**成功，之后才能继续。
   - 如果它失败，请停止并报告解析错误；不要仅依赖单个贡献模板层继续执行。
   - 如果 `.specify/memory/constitution.md` 存在，请将其加载为当前项目专有取值与修订内容的来源。
     在应用新解析出的脚手架时，保留仍然适用的信息。
   - 如果它不存在，则使用解析出的模板作为初始文档。
   - 不要回写任何带版本的模板层。
   - 识别每一个形如 `[ALL_CAPS_IDENTIFIER]` 的占位符标记。
   **重要**：用户可能要求比模板中使用的原则数量更少或更多。如果指定了数量，请遵守该数量——沿用通用模板结构。你将据此更新文档。

2. 收集/推导占位符的取值：
   - 如果用户输入（对话）提供了某个值，则使用它。
   - 否则从现有仓库上下文推断（README、docs、如果内嵌则包含先前的章程版本）。
   - 对于治理日期：`RATIFICATION_DATE` 是原始采纳日期（如果未知，询问或标记为 TODO），`LAST_AMENDED_DATE` 如果发生了变更则为今天，否则保留原来的值。
   - `CONSTITUTION_VERSION` 必须按照语义化版本规则递增：
     - MAJOR：不向后兼容的治理/原则删除或重新定义。
     - MINOR：新增原则/章节，或实质性扩展了指导内容。
     - PATCH：澄清、措辞、拼写修正、非语义性润色。
   - 如果版本递增类型不明确，请在定稿前说明理由。

3. 以解析出的模板作为必需结构，起草更新后的章程内容：
   - 用具体文字替换每一个占位符（除项目已明确选择暂不定义、有意保留的模板槽位外，不留任何方括号标记——对任何保留项都要明确说明理由）。
   - 保留标题层级，注释在替换后可删除，除非它们仍能提供澄清性指导。
   - 确保每个原则章节包含：简洁的名称行、一个（或一组条目）承载不可协商规则的段落、以及在理由不明显时给出的明确说明。
   - 确保治理章节列出修订流程、版本策略与合规审查预期。

4. 在更新后，于章程文件顶部生成一个以 HTML 注释形式存在的同步影响报告（Sync Impact Report）。
   该报告是供人审查本次修订的临时草稿材料，而非治理内容；预期在修订后的章程文件提交之前将其删除。
   - 版本变更：旧 → 新
   - 被修改的原则列表（若重命名，写出旧标题 → 新标题）
   - 新增章节
   - 删除章节
   - 若有占位符被有意延后，则列出后续 TODO。

5. 最终输出前的校验：
   - 不残留任何未解释的方括号标记。
   - 版本行与报告一致。
   - 日期为 ISO 格式 YYYY-MM-DD。
   - 原则表述是陈述性的、可测试的，且不含模糊措辞（将"should"在适当处替换为 MUST/SHOULD 并说明理由）。

6. 将完成的章程写回 `.specify/memory/constitution.md`（覆盖）。

7. 向用户输出最终摘要，包含：
   - 新版本号与递增理由。
   - 任何 TODO 占位符或需要人工跟进处理的延后项。
   - 建议的提交信息（例如 `docs: amend constitution to vX.Y.Z (principle additions + governance update)`）。
   - 针对任何延后的非治理性意图给出一个 `Next Actions` 章节。

格式与风格要求：

- 使用与模板完全一致的 Markdown 标题（不要降低或提升层级）。
- 长理由行应折行以保持可读性（最好少于 100 字符），但不要用生硬的断行强行限制。
- 各章节之间保留一个空行。
- 避免行尾多余空白。

如果用户只提供了部分更新（例如只修改了一条原则），仍要执行校验与版本决策步骤。

如果缺少关键信息（例如确实未知的批准日期），插入 `TODO(<FIELD_NAME>): explanation`，并在同步影响报告的延后项下列出。

只写入 `.specify/memory/constitution.md`；不要创建或修改模板源文件。

## 执行后检查

**检查扩展钩子（在更新章程之后）**：
检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取它并查找 `hooks.after_constitution` 键下的条目
- 如果 YAML 无法解析或无效，不要静默跳过：告知用户 `.specify/extensions.yml` 无法读取（附上解析器错误），并且未检查任何钩子，包括其中注册的任何强制钩子（`optional: false`），然后正常继续
- 过滤掉 `enabled` 明确为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为已启用。
- 对于每个保留下来的钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或该字段为 null/空，则将该钩子视为可执行
  - 如果钩子定义了非空的 `condition`，则跳过该钩子，将条件求值留给 HookExecutor 实现处理
- 在根据钩子命令名构造命令调用时，将点号（`.`）替换为连字符（`-`）。例如，`speckit.git.commit` → `$speckit-git-commit`。
- 对于每个可执行钩子，根据其 `optional` 标志输出以下内容：
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示词：{prompt}
    执行方式：`/{command}`
    ```
  - **强制钩子**（`optional: false`）：
    ```
    ## 扩展钩子

    **自动钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}
    ```
    输出上述代码块之后，你**必须**真正调用该钩子并等待其结束，然后才能继续。请按你在当前 agent/会话中运行命令的相同方式运行它（实际调用方式可能与上面显示的 `{command}` 字面标识不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 的方式运行）。仅输出该代码块并不会运行钩子。
- 如果没有注册任何钩子，或 `.specify/extensions.yml` 不存在，则静默跳过
