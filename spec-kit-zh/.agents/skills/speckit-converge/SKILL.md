---
name: "speckit-converge"
description: "对照特性的规格、技术方案与任务清单评估当前代码库，再把所有尚未构建的剩余工作作为新任务追加到 tasks.md，以便 implement 能够完成它们。"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/converge.md"
---


## 用户输入

```text
$ARGUMENTS
```

在继续之前，你**必须**考虑用户输入（若非空）。

## 执行前检查

**检查扩展钩子（在收敛之前）**：

- 检查项目根目录下是否存在 `.specify/extensions.yml`。
- 若存在，读取它并查找 `hooks.before_converge` 键下的条目
- 若该 YAML 无法解析或无效，不要静默跳过：告知用户 `.specify/extensions.yml` 无法读取（附上解析器错误），并且没有检查任何钩子，包括其中注册的强制钩子（`optional: false`），然后正常继续
- 过滤掉 `enabled` 显式为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为启用。
- 对每个剩余钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 若钩子没有 `condition` 字段，或其值为 null/空，则将该钩子视为可执行
  - 若钩子定义了非空 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现
- 在依据钩子命令名构造命令调用时，把点（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对每个可执行钩子，依据其 `optional` 标志输出以下内容：
  - **可选钩子**（`optional: true`）：

    ```text
    ## 扩展钩子

    **可选前置钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示词：{prompt}
    执行方式：`/{command}`
    ```

  - **强制钩子**（`optional: false`）：

    ```text
    ## 扩展钩子

    **自动前置钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}

    在继续前往目标之前，等待该钩子命令的结果。
    ```
    输出上述代码块之后，你必须真正调用该钩子并等待它结束，然后才能继续。以你在本 agent/本会话中运行该命令的同样方式来运行它（调用形式可能与上面显示的 `{command}` 字面 id 不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 运行）。仅输出代码块并不会执行钩子。

- 若没有注册任何钩子，或 `.specify/extensions.yml` 不存在，则静默跳过

## 目标

缩小特性规格说明、技术方案与任务清单所要求的内容，同代码库当前实现
之间的差距。把 `spec.md`、`plan.md` 和 `tasks.md` 读作**意图的唯一来源**
（项目章程作为约束性规范），评估代码的当前状态，判断哪些需求、
验收标准、方案决策与既有任务尚未满足、未完成或仅部分满足，并把
**每一项剩余工作作为新的、可追溯的任务**追加到 `tasks.md` 底部，以便
`$speckit-implement` 能够完成它。本命令必须只在 `$speckit-implement`
已针对当前 `tasks.md` 运行过、且 `$speckit-tasks` 已产出完整的
`tasks.md` 之后运行。

它**不是** diff 工具，也**不**跟踪变更。它评估代码相对于该特性产物的当前
状态——不涉及 git、不做分支比较、不看历史。

## 运行约束

**仅追加，永不重写**：本命令**唯一**的写入，是向 `tasks.md` 追加一个新的
`## Phase N: Convergence` 小节。它不得：

- 以任何方式修改 `spec.md` 或 `plan.md`；
- 重写、重新编号、重排或删除任何既有任务（包括来自先前
  Convergence 阶段的任务）；
- 修改、创建或删除任何应用代码——完成追加的任务是
  `$speckit-implement` 的职责。

当代码库已经满足全部内容时，本命令必须让 `tasks.md`
**逐字节保持不变**（不写空的 Convergence 标题），并报告干净的结果。

**章程的权威性**：项目章程（`.specify/memory/constitution.md`）
**不可协商**。违反 MUST 原则的代码属于最高严重程度的发现，并
产出相应的整改任务。若章程仍是未填写的模板，
则优雅地跳过章程检查，而不是失败。

## 执行步骤

### 1. 初始化收敛上下文

在仓库根目录运行一次 `.specify/scripts/bash/check-prerequisites.sh --json --require-spec --require-tasks --include-tasks`，并解析 JSON，取得 FEATURE_DIR 与 AVAILABLE_DOCS。推导绝对路径：

- SPEC = FEATURE_DIR/spec.md
- PLAN = FEATURE_DIR/plan.md
- TASKS = FEATURE_DIR/tasks.md
- CONSTITUTION = `.specify/memory/constitution.md`（若存在）
若缺少 `spec.md`、`plan.md` 或 `tasks.md`，则停止，并给出清晰、可操作的提示，指明需要运行的
前置命令（缺少规格时运行 `$speckit-specify`，缺少技术方案时运行 `$speckit-plan`，
缺少任务清单时运行 `$speckit-tasks`）。不要产出部分输出。
对于参数中的单引号，例如 "I'm Groot"，使用转义语法：如 'I'\''m Groot'（或尽可能使用双引号："I'm Groot"）。

### 2. 加载产物（渐进式披露）

只从每个产物中加载最小必要的上下文：

**来自 spec.md：**

- 功能需求（FR-###）
- 成功标准（SC-###）——只包含需要可构建工作的条目；排除
  发布后结果指标与业务 KPI
- 用户故事及其验收场景
- 边界情况（若存在）

**来自 plan.md：**

- 架构/技术栈选择与技术决策
- 数据模型引用
- 阶段与具名触点（技术方案声明将创建或编辑的文件/组件）
- 技术约束

**来自 tasks.md：**

- 任务 ID（用于计算下一个 ID 与下一个阶段编号）
- 描述、阶段分组以及所引用的文件路径

**来自章程（若已不是未填写的模板）：**

- 原则名称与 MUST/SHOULD 规范性陈述

### 3. 构建意图清单

建立内部模型（不要原样回显产物）：

- **需求清单**：为每个 FR-### / SC-### / 用户故事验收
  场景（例如 `US1/AC2`）建立一个稳定键，再加上施加可构建
  义务的技术方案决策与章程原则。
- **代码范围映射**：依据 `plan.md` 和 `tasks.md` 中出现的文件路径，加上对
  每条需求所描述概念的关键词搜索，推导出评估范围内
  的源文件与组件集合。把评估限定在这些范围内——**不要**
  推断超出产物所定义的范畴。

### 4. 评估代码库并分类发现

把每个既有任务都纳入意图清单，无论其复选框状态或
所属收敛阶段：完成声明不构成证据。对照
规格、技术方案、任务清单和章程核实当前行为；对于纠正性任务链，评估最终
产生的行为，而不是已被取代的实现细节。既检查未满足的义务，也检查
与既定意图相冲突、超出既定意图或落在其之外的实现。

对意图清单中的每一项，检查范围内的当前代码，仅在
存在缺口时产出一条 `Finding`。按**缺口类型**对每条发现分类：

- **`missing`**：所需工作在代码中完全缺失。
- **`partial`**：工作已存在，但尚未完全满足该需求 /
  验收标准 / 方案决策。
- **`contradicts`**：代码所做的某事与既定意图或
  章程 MUST 原则相冲突。
- **`unrequested`**：代码包含规格、技术方案或任务清单未要求的工作
  （仅为提示而呈现——收敛**不会**删除代码，只会追加一项任务以
  审查/说明理由或将其移除）。

每条 `Finding` 记录：一个稳定 id、它所追溯的 `source-ref`、`gap-type`、
一个严重程度，以及带有证据（所观察的文件/区域）的简短人类可读描述。

**边界情况：**

- **几乎或还没有代码**：把整个既定范围都视为 `missing` 的剩余工作
  而不是失败。
- **没有剩余工作**：产生零条发现，并走第 7 步中的已收敛分支。

### 5. 评定严重程度

- **CRITICAL**：违反章程 MUST 原则，或某一 `missing`/`contradicts` 缺口
  阻断了 P1 用户故事的基线功能。
- **HIGH**：核心功能需求或验收标准上的 `missing` 或 `partial`
  缺口。
- **MEDIUM**：次要需求上的 `partial` 缺口，或理由不明的
  `unrequested` 新增内容。
- **LOW**：轻微的部分缺口、打磨项，或低风险的 `unrequested` 新增内容。

### 6. 呈现会话内发现摘要

在追加任何内容之前，先输出一份紧凑的、按严重程度分级的摘要（此时还不写文件）：

## 收敛发现

| ID | 缺口类型 | 严重程度 | 来源 | 证据 | 剩余工作 |
|----|----------|----------|--------|----------|----------------|
| F1 | missing  | HIGH     | FR-008 | 示例：写入 tasks.md 时未在 path/to/module.py 中检测到仅追加保护 | 添加仅追加强制约束 |

**摘要指标：**

- 已检查的需求 / 验收标准
- 已检查的方案决策
- 已检查的章程原则（或“跳过——模板”）
- 按缺口类型统计的发现（missing / partial / contradicts / unrequested）
- 按严重程度统计的发现

### 7. 追加收敛任务（或报告已收敛）

**若存在一条或多条可执行的发现**（`tasks_appended` 结果）：

按追加契约，追加到 `tasks.md` 的**末尾**：

1. 扫描所有既有任务 ID；令 `M` 为最大值。确定下一个阶段编号 `N`
   （既有最高阶段 + 1）。
2. 写入一个单独的新小节标题 `## Phase N: Convergence`。
3. 为每条可执行的发现输出一个检查清单条目，按 CRITICAL/HIGH 优先排序，
   并分配零填充 ID `T{M+1:03d}, T{M+2:03d}, …`：

   ```markdown
   - [ ] T042 <祈使式描述> per <source-ref> (<gap-type>)
   ```

   `<source-ref>` 把任务追溯到其来源：例如 `FR-003`、`SC-002`、
   `US1/AC2`、`plan: storage decision`、`Constitution II`。

   `<gap-type>` 取值为 `missing`、`partial`、`contradicts`、`unrequested` 之一。

   违反章程的任务必须最先输出，并标注为
   `CRITICAL`。
4. 绝不重用或重新编号既有 ID。若已存在先前的 Convergence 阶段，在其下方
   新增一个独立编号的阶段——不要改动旧阶段。

**若没有可执行的发现**（`converged` 结果）：

- **不要**以任何方式修改 `tasks.md`——不写空的阶段标题。
- 报告：**“✅ 已收敛——实现满足规格、技术方案与任务清单。”**
- 附上已检查内容的汇总计数。

### 8. 提供下一步操作（交接）

- 在 `tasks_appended` 情况下：说明在哪个阶段下追加了多少任务，并建议
  运行 `$speckit-implement` 完成它们；提示后续再运行一次
  收敛会发现更少或没有剩余项。
- 在 `converged` 情况下：建议进入评审 / 发起 PR。该特性的既定范围内
  无需再做实现。

### 9. 检查扩展钩子

产出结果后，检查项目根目录下是否存在 `.specify/extensions.yml`。

- 若存在，读取它并查找 `hooks.after_converge` 键下的条目
- 若该 YAML 无法解析或无效，不要静默跳过：告知用户 `.specify/extensions.yml` 无法读取（附上解析器错误），并且没有检查任何钩子，包括其中注册的强制钩子（`optional: false`），然后正常继续
- 过滤掉 `enabled` 显式为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为启用。
- 对每个剩余钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 若钩子没有 `condition` 字段，或其值为 null/空，则将该钩子视为可执行
  - 若钩子定义了非空 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现
- 在列出任何钩子之前，先在会话内报告收敛结果（`converged` 或 `tasks_appended`），
  以便用户决定是否运行可选的后继命令。
- 在依据钩子命令名构造命令调用时，把点（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对每个可执行钩子，依据其 `optional` 标志输出以下内容：
  - **可选钩子**（`optional: true`）：

    ```text
    ## 扩展钩子

    **可选钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示词：{prompt}
    执行方式：`/{command}`
    ```

  - **强制钩子**（`optional: false`）：

    ```text
    ## 扩展钩子

    **自动钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}
    ```
    输出上述代码块之后，你必须真正调用该钩子并等待它结束，然后才能继续。以你在本 agent/本会话中运行该命令的同样方式来运行它（调用形式可能与上面显示的 `{command}` 字面 id 不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 运行）。仅输出代码块并不会执行钩子。

- 若没有注册任何钩子，或 `.specify/extensions.yml` 不存在，则静默跳过
