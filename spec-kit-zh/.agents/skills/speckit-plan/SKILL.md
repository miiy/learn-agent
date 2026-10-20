---
name: "speckit-plan"
description: "使用 plan 技术方案模板执行实现规划工作流，生成设计产物。"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/plan.md"
---


## 用户输入

```text
$ARGUMENTS
```

在继续之前，你**必须**考虑用户输入（如果非空）。

## 执行前检查

**检查扩展钩子（在规划之前）**：
- 检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取它并查找 `hooks.before_plan` 键下的条目
- 如果 YAML 无法解析或无效，不要静默跳过：告诉用户 `.specify/extensions.yml` 无法读取（包含解析器错误），并且没有检查任何钩子，包括其中注册的任何强制钩子（`optional: false`），然后正常继续
- 过滤掉 `enabled` 显式为 `false` 的钩子。将没有 `enabled` 字段的钩子默认视为已启用。
- 对于每个剩余的钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或者该字段为 null/空，则将该钩子视为可执行
  - 如果钩子定义了非空的 `condition`，则跳过该钩子，将条件求值留给 HookExecutor 实现
- 从钩子命令名构造命令调用时，将点号（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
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

    继续前往执行提纲（Outline）之前，等待钩子命令返回结果。
    ```
    输出上述块后，你**必须**实际调用该钩子并等待其完成，然后再继续。按照你在当前 agent/会话中运行该命令的相同方式来运行它（调用形式可能不同于上面显示的 `{command}` 字面 id，例如 skills 模式下的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 运行它）。仅输出该块并不代表运行了钩子。
- 如果没有注册钩子或 `.specify/extensions.yml` 不存在，则静默跳过

## 大纲

1. **初始化**：从仓库根目录运行 `.specify/scripts/bash/setup-plan.sh --json`，并从 JSON 中解析 FEATURE_SPEC、IMPL_PLAN、FEATURE_DIR、BRANCH。对于参数中的单引号，例如 "I'm Groot"，使用转义语法：如 'I'\''m Groot'（或尽可能使用双引号："I'm Groot"）。

2. **加载上下文**：读取 FEATURE_SPEC 和 `.specify/memory/constitution.md`。加载 IMPL_PLAN 模板（已复制）。

3. **执行 plan 技术方案工作流**：遵循 IMPL_PLAN 模板中的结构来：
   - 填写技术上下文（将未知项标记为 "NEEDS CLARIFICATION"）
   - 从项目章程填写章程检查（Constitution Check）小节
   - 评估评审关卡（违规且无正当理由时报 ERROR）
   - 阶段 0：生成 research.md（解决所有 NEEDS CLARIFICATION）
   - 阶段 1：生成 data-model.md、contracts/、quickstart.md
   - 在完成设计后重新评估章程检查

## 强制性的执行后钩子

**在向用户报告完成之前，你必须完成本节。**

检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果不存在，或者 `hooks.after_plan` 下没有注册任何钩子，则跳到完成报告。
- 如果存在，读取它并查找 `hooks.after_plan` 键下的条目。
- 如果 YAML 无法解析或无效，不要静默跳过：告诉用户 `.specify/extensions.yml` 无法读取（包含解析器错误），并且没有检查任何钩子，包括其中注册的任何强制钩子（`optional: false`），然后继续到完成报告。
- 过滤掉 `enabled` 显式为 `false` 的钩子。将没有 `enabled` 字段的钩子默认视为已启用。
- 对于每个剩余的钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或者该字段为 null/空，则将该钩子视为可执行
  - 如果钩子定义了非空的 `condition`，则跳过该钩子，将条件求值留给 HookExecutor 实现
- 从钩子命令名构造命令调用时，将点号（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对于每个可执行钩子，根据其 `optional` 标志输出以下内容：
  - **强制钩子**（`optional: false`）——**你必须为每个强制钩子输出 `EXECUTE_COMMAND:`**：
    ```
    ## 扩展钩子

    **自动钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}
    ```
    输出上述代码块之后，你**必须**真正调用该钩子并等待其结束，才能继续。按照你在当前 agent／会话中运行该命令的相同方式来运行它（调用形式可能不同于上面显示的 `{command}` 字面 id，例如 skills 模式下的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 运行它）。仅输出代码块并不会执行钩子。
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示词：{prompt}
    执行方式：`/{command}`
    ```

## 完成报告

命令在阶段 1 设计之后结束。报告分支、IMPL_PLAN 路径以及生成的设计产物。

## 阶段

### 阶段 0：大纲与研究

1. **从上面的技术上下文中提取未知项**：
   - 对于每个 NEEDS CLARIFICATION → 研究任务
   - 对于每个依赖项 → 最佳实践任务
   - 对于每个集成 → 模式任务

2. **生成并分派研究代理**：

   ```text
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **在 `research.md` 中汇总发现**，使用以下格式：
   - 决策（Decision）：[选定了什么]
   - 理由（Rationale）：[为什么选择它]
   - 考虑过的替代方案（Alternatives considered）：[还评估了什么]

**输出**：research.md，其中所有 NEEDS CLARIFICATION 均已解决

### 阶段 1：设计与契约

**前提条件：** `research.md` 已完成

1. **从功能规格中提取实体** → `data-model.md`：
   - 实体名称、字段、关系
   - 来自需求中的校验规则
   - 状态流转（如适用）

2. **定义接口契约**（如果项目有外部接口）→ `/contracts/`：
   - 识别项目向用户或其他系统暴露哪些接口
   - 记录适合项目类型的契约格式
   - 示例：库的公共 API、CLI 工具的命令模式、Web 服务的端点、解析器的文法、应用程序的 UI 契约
   - 如果项目纯属内部使用（构建脚本、一次性工具等），则跳过

3. **创建快速验证指南** → `quickstart.md`：
   - 记录可运行的验证场景，以证明该功能可以端到端工作
   - 包含前提条件、初始化命令、测试/运行命令以及预期结果
   - 使用指向契约和数据模型细节的链接或引用，而不是重复它们
   - 不要包含完整的实现代码、模型/服务/控制器主体、迁移或完整的测试套件
   - 将此产物保持为验证/运行指南；实现细节属于 `tasks.md` 和实现阶段

**输出**：data-model.md、/contracts/*、quickstart.md

## 关键规则

- 文件系统操作使用绝对路径；文档中的引用使用项目相对路径
- 评审关卡失败或澄清未解决时报 ERROR

## 完成条件

- [ ] 已执行 plan 技术方案工作流并生成设计产物
- [ ] 已按照上面「强制性的执行后钩子」中的规则分派或跳过扩展钩子
- [ ] 已向用户报告完成情况，包含分支、技术方案路径以及生成的设计产物
