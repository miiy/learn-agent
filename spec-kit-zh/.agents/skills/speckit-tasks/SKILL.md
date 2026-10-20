---
name: "speckit-tasks"
description: "基于可用的设计产物，为该功能生成可执行的、按依赖顺序排列的 tasks.md。"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/tasks.md"
---


## 用户输入

```text
$ARGUMENTS
```

在继续之前，你**必须**考虑用户的输入（若不为空）。

## 执行前检查

**检查扩展（extension）钩子（hook）（在生成任务清单之前）**：
- 检查项目根目录下是否存在 `.specify/extensions.yml`。
- 若存在，读取该文件并查找 `hooks.before_tasks` 键下的条目
- 若 YAML 无法解析或无效，不要静默跳过：告知用户无法读取 `.specify/extensions.yml`（附上解析器错误），并且未检查任何钩子，包括其中注册的任何强制（`optional: false`）钩子，然后正常继续
- 过滤掉 `enabled` 显式为 `false` 的钩子。将没有 `enabled` 字段的钩子视为默认启用。
- 对于每个剩余的钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 若钩子没有 `condition` 字段，或该字段为 null/空，则将该钩子视为可执行
  - 若钩子定义了非空的 `condition`，跳过该钩子，将条件求值留给 HookExecutor 的实现
- 由钩子命令名构造命令调用时，将点（`.`）替换为连字符（`-`）。例如，`speckit.git.commit` → `$speckit-git-commit`。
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

    在继续进入大纲（Outline）之前，等待该钩子命令的结果。
    ```
    输出上述代码块后，你**必须**实际调用该钩子并等待它结束再继续。以你在本 agent/会话中自行运行该命令的方式运行它（实际调用形式可能与上面显示的 `{command}` 字面 ID 不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 的形式运行）。仅输出代码块并不会运行该钩子。
- 若没有注册任何钩子，或 `.specify/extensions.yml` 不存在，则静默跳过

## 大纲

1. **初始化**：从仓库根目录运行 `.specify/scripts/bash/setup-tasks.sh --json`，并解析 FEATURE_DIR、TASKS_TEMPLATE_CONTENT、TASKS_TEMPLATE 和 AVAILABLE_DOCS 列表。提供 `FEATURE_DIR` 与 `TASKS_TEMPLATE` 时，它们必须是绝对路径。`AVAILABLE_DOCS` 是 `FEATURE_DIR` 下可用文档的名称/相对路径列表（例如 `research.md` 或 `contracts/`）。对于参数中的单引号，例如 "I'm Groot"，使用转义语法：如 'I'\''m Groot'（或尽可能使用双引号："I'm Groot"）。

2. **加载设计文档**：从 FEATURE_DIR 读取：
   - **必需**：plan.md（技术栈、库、结构）、spec.md（带优先级的用户故事）
   - **可选**：data-model.md（实体）、contracts/（接口契约）、research.md（决策）、quickstart.md（测试场景）
   - **若存在**：加载 `.specify/memory/constitution.md`，获取项目原则与治理约束
   - 注意：并非所有项目都具备全部文档。根据实际可用的内容生成任务。

3. **执行任务生成工作流**：
   - 加载 plan.md，提取技术栈、库、项目结构
   - 加载 spec.md，提取用户故事及其优先级（P1、P2、P3 等）
   - 若 data-model.md 存在：提取实体并映射到用户故事
   - 若 contracts/ 存在：将接口契约映射到用户故事
   - 若 research.md 存在：提取用于初始化任务的决策
   - 按用户故事组织生成任务（见下文「任务生成规则」）
   - 生成展示用户故事完成顺序的依赖图
   - 为每个用户故事创建并行执行示例
   - 校验任务完整性（每个用户故事都具备所有必需任务、可独立测试）

4. **生成 tasks.md**：使用 TASKS_TEMPLATE_CONTENT（来自上述 JSON 输出）作为结构。为兼容省略 TASKS_TEMPLATE_CONTENT 的旧版初始化脚本，改为读取 TASKS_TEMPLATE。填入：
   - plan.md 中正确的功能名称
   - 第 1 阶段：初始化任务（项目初始化）
   - 第 2 阶段：基础任务（所有用户故事的阻塞性前置条件）
   - 第 3 阶段及之后：每个用户故事一个阶段（按 spec.md 中的优先级顺序）
   - 每个阶段包含：故事目标、独立测试标准、测试（若要求）、实现任务
   - 最后阶段：打磨与横切关注点
   - 所有任务必须遵循严格的检查清单格式（见下文「任务生成规则」）
   - 每个任务都有清晰的文件路径
   - 依赖关系小节，展示故事的完成顺序
   - 每个故事的并行执行示例
   - 实现策略小节（MVP 优先，增量交付）

## 强制执行的后置钩子

**在向用户报告完成之前，你必须完成本节。**

检查项目根目录下是否存在 `.specify/extensions.yml`。
- 若不存在，或 `hooks.after_tasks` 下没有注册任何钩子，跳转到完成报告。
- 若存在，读取该文件并查找 `hooks.after_tasks` 键下的条目。
- 若 YAML 无法解析或无效，不要静默跳过：告知用户无法读取 `.specify/extensions.yml`（附上解析器错误），并且未检查任何钩子，包括其中注册的任何强制（`optional: false`）钩子，然后继续到完成报告。
- 过滤掉 `enabled` 显式为 `false` 的钩子。将没有 `enabled` 字段的钩子视为默认启用。
- 对于每个剩余的钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 若钩子没有 `condition` 字段，或该字段为 null/空，则将该钩子视为可执行
  - 若钩子定义了非空的 `condition`，跳过该钩子，将条件求值留给 HookExecutor 的实现
- 由钩子命令名构造命令调用时，将点（`.`）替换为连字符（`-`）。例如，`speckit.git.commit` → `$speckit-git-commit`。
- 对于每个可执行钩子，根据其 `optional` 标志输出以下内容：
  - **强制钩子**（`optional: false`）——**你必须为每个强制钩子输出 `EXECUTE_COMMAND:`**：
    ```
    ## 扩展钩子

    **自动钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}
    ```
    输出上述代码块后，你**必须**实际调用该钩子并等待它结束再继续。以你在本 agent/会话中自行运行该命令的方式运行它（实际调用形式可能与上面显示的 `{command}` 字面 ID 不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 的形式运行）。仅输出代码块并不会运行该钩子。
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

输出生成的 tasks.md 路径及摘要：
- 任务总数
- 每个用户故事的任务数
- 识别出的并行机会
- 每个故事的独立测试标准
- 建议的 MVP 范围（通常仅为用户故事 1）
- 格式校验：确认所有任务都遵循检查清单格式（复选框、ID、标签、文件路径）

任务生成的上下文：$ARGUMENTS

tasks.md 应当可直接执行——每个任务都必须足够具体，使 LLM 无需额外上下文即可完成。

## 任务生成规则

**关键**：任务必须按用户故事组织，以支持独立实现与测试。

**测试是可选的**：仅当功能规格说明中明确要求，或用户要求采用 TDD 方法时，才生成测试任务。

### 检查清单格式（必需）

每个任务必须严格遵循以下格式：

```text
- [ ] [TaskID] [P?] [Story?] Description with file path
```

**格式组成**：

1. **复选框**：始终以 `- [ ]` 开头（Markdown 复选框）
2. **任务 ID**：按执行顺序的连续编号（T001、T002、T003……）
3. **[P] 标记**：仅当任务可并行时包含（涉及不同文件、不依赖未完成的任务）
4. **[Story] 标签**：仅用户故事阶段的任务必需
   - 格式：[US1]、[US2]、[US3] 等（对应 spec.md 中的用户故事）
   - 初始化阶段：无故事标签
   - 基础阶段：无故事标签
   - 用户故事阶段：必须有故事标签
   - 打磨阶段：无故事标签
5. **描述**：清晰的动作，包含确切的文件路径

**示例**：

- ✅ 正确：`- [ ] T001 Create project structure per implementation plan`
- ✅ 正确：`- [ ] T005 [P] Implement authentication middleware in src/middleware/auth.py`
- ✅ 正确：`- [ ] T012 [P] [US1] Create User model in src/models/user.py`
- ✅ 正确：`- [ ] T014 [US1] Implement UserService in src/services/user_service.py`
- ❌ 错误：`- [ ] Create User model`（缺少 ID 与 Story 标签）
- ❌ 错误：`T001 [US1] Create model`（缺少复选框）
- ❌ 错误：`- [ ] [US1] Create User model`（缺少任务 ID）
- ❌ 错误：`- [ ] T001 [US1] Create model`（缺少文件路径）

### 任务组织

1. **来自用户故事（spec.md）**——主要组织方式：
   - 每个用户故事（P1、P2、P3……）拥有独立阶段
   - 将该故事所需的所有相关组件映射到该故事：
     - 该故事所需的模型
     - 该故事所需的服务
     - 该故事所需的接口/UI
     - 若要求测试：该故事专属的测试
   - 标注故事间依赖（大多数故事应当相互独立）

2. **来自契约**：
   - 将每个接口契约 → 映射到其所服务的用户故事
   - 若要求测试：每个接口契约 → 在该故事阶段中，实现之前的契约测试任务 [P]

3. **来自数据模型**：
   - 将每个实体映射到需要它的用户故事
   - 若实体服务于多个故事：放入最早的故事或初始化阶段
   - 关系 → 相应故事阶段中的服务层任务
   - 对于 data-model.md 中每个带约束的字段（最大长度、可空/必填、枚举值、校验规则），在任务描述中逐字引用该约束，以免留待实现时自行决定

4. **来自初始化/基础设施**：
   - 共享基础设施 → 初始化阶段（第 1 阶段）
   - 基础/阻塞性任务 → 基础阶段（第 2 阶段）
   - 特定故事的初始化 → 放在该故事阶段内

### 阶段结构

- **第 1 阶段**：初始化（项目初始化）
- **第 2 阶段**：基础（阻塞性前置条件——必须在用户故事之前完成）
- **第 3 阶段及之后**：按优先级顺序的用户故事（P1、P2、P3……）
  - 每个故事内部：测试（若要求）→ 模型 → 服务 → 端点 → 集成
  - 每个阶段都应当是一个完整、可独立测试的增量
- **最后阶段**：打磨与横切关注点

## 完成条件

- [ ] tasks.md 已生成，包含所有阶段、任务 ID 与文件路径
- [ ] 扩展钩子已按上文「强制执行的后置钩子」中的规则分发或跳过
- [ ] 已向用户报告完成情况，包含任务数量、故事拆分与 MVP 范围
