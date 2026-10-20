---
name: "speckit-analyze"
description: "在任务生成之后，对 spec.md、plan.md 与 tasks.md 做一次非破坏性的跨产物一致性与质量分析。"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/analyze.md"
---


## 用户输入

```text
$ARGUMENTS
```

在继续之前，你**必须**考虑用户输入（如果非空）。

## 执行前检查

**检查扩展钩子（分析之前）**：
- 检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取它，查找 `hooks.before_analyze` 键下的条目
- 如果 YAML 无法解析或格式非法，不要静默跳过：告诉用户无法读取 `.specify/extensions.yml`（附上解析器错误），并且没有检查任何钩子，包括其中注册的强制钩子（`optional: false`），然后正常继续
- 过滤掉 `enabled` 显式为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为启用。
- 对每个剩余钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或该字段为 null/空，视为可执行钩子
  - 如果钩子定义了非空的 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现
- 当根据钩子命令名构造命令调用时，把点（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对每个可执行钩子，根据其 `optional` 标志输出以下内容：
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

    继续前往目标（Goal）之前，等待钩子命令返回结果。
    ```
    输出上述代码块之后，你**必须**真正调用该钩子并等待其结束，才能继续。调用方式与你在本 agent／会话中自行运行该命令的方式相同（实际调用形式可能与上面展示的字面 `{command}` id 不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 方式运行）。仅输出代码块并不会执行钩子。
- 如果没有注册钩子，或 `.specify/extensions.yml` 不存在，静默跳过

## 目标

在实现之前，找出三个核心产物（`spec.md`、`plan.md`、`tasks.md`）之间的不一致、重复、歧义与规格不足项。本命令**必须**只在 `$speckit-tasks` 已成功产出完整 `tasks.md` 之后运行。

## 运行约束

**严格只读**：**不要**修改任何文件。输出一份结构化的分析报告。可选地提供修复方案（用户必须明确同意之后，才会手动调用后续的编辑命令）。

**章程权威性**：在本分析范围内，项目章程（`.specify/memory/constitution.md`）是**不可谈判**的。与章程的冲突自动视为 CRITICAL，必须调整 spec、plan 或 tasks——而不是稀释原则、重新解释原则，或静默忽略原则。如果原则本身需要修改，那必须在 `$speckit-analyze` 之外单独、显式地更新章程。

## 执行步骤

### 1. 初始化分析上下文

在仓库根目录运行一次 `.specify/scripts/bash/check-prerequisites.sh --json --require-spec --require-tasks --include-tasks`，解析返回的 JSON，取得 FEATURE_DIR 与 AVAILABLE_DOCS。推导绝对路径：

- SPEC = FEATURE_DIR/spec.md
- PLAN = FEATURE_DIR/plan.md
- TASKS = FEATURE_DIR/tasks.md

如果任何必需文件缺失，中止并给出错误信息（提示用户运行缺失的前置命令）。
对于参数中的单引号（例如 "I'm Groot"），使用转义写法：如 `'I'\''m Groot'`（或者尽量用双引号：`"I'm Groot"`）。

### 2. 加载产物（渐进式披露）

只从每个产物中加载最小必要上下文：

**来自 spec.md：**

- 概述／上下文
- 功能需求
- 成功标准（可度量的结果——例如性能、安全、可用性、用户成功率、业务影响）
- 用户故事
- 边界情况（如果存在）

**来自 plan.md：**

- 架构／技术栈选择
- 数据模型引用
- 阶段划分
- 技术约束

**来自 tasks.md：**

- 任务 ID
- 描述
- 阶段分组
- 并行标记 [P]
- 引用到的文件路径

**来自章程：**

- 加载 `.specify/memory/constitution.md` 用于原则校验

### 3. 构建语义模型

建立内部表示（不要把原始产物内容放进输出）：

- **需求清单**：对每个功能需求（FR-###）与成功标准（SC-###）记录一个稳定键。如果存在显式的 FR-/SC- 标识符，就用它作为主键；同时可选地为可读性生成一个祈使短语 slug（例如 "User can upload file" → `user-can-upload-file`）。只纳入需要可构建工作的成功标准项（例如负载测试基础设施、安全审计工具），排除上线后的结果指标与业务 KPI（例如 "Reduce support tickets by 50%"）。
- **用户故事／操作清单**：带有验收标准的离散用户操作
- **任务覆盖映射**：把每个任务映射到一个或多个需求或故事（依据关键词推断／显式引用模式，如 ID 或关键短语）
- **章程规则集**：提取原则名称与 MUST/SHOULD 规范性陈述

### 4. 检测轮次（令牌高效分析）

聚焦高信号发现。最多 50 条发现；其余汇总到溢出摘要中。

#### A. 重复检测

- 识别近似重复的需求
- 标记质量较低的表述，建议合并

#### B. 歧义检测

- 标记缺乏可度量标准的模糊形容词（fast、scalable、secure、intuitive、robust）
- 标记未解决的占位符（TODO、TKTK、???、`<placeholder>` 等）

#### C. 规格不足

- 有动词但缺少对象或可度量结果的需求
- 用户故事与验收标准未对齐
- 任务引用了 spec/plan 中未定义的文件或组件

#### D. 章程一致性

- 任何与 MUST 原则冲突的需求或方案要素
- 缺失章程规定的章节或质量关卡

#### E. 覆盖缺口

- 没有任何关联需求的任务
- 没有映射到需求／故事的任务
- 需要可构建工作（性能、安全、可用性）的成功标准未体现在任务中

#### F. 不一致

- 术语漂移（同一概念在不同文件中叫法不同）
- plan 中引用了数据实体但 spec 中不存在（或反之）
- 任务顺序矛盾（例如没有依赖说明时，集成任务排在基础搭建任务之前）
- 需求冲突（例如一个要求 Next.js，另一个指定 Vue）

### 5. 严重程度判定

使用以下启发式规则为发现排优先级：

- **CRITICAL**：违反章程 MUST、缺失核心 spec 产物，或某需求零覆盖且阻断了基线功能
- **HIGH**：重复或冲突的需求、模糊的安全／性能属性、不可测试的验收标准
- **MEDIUM**：术语漂移、缺失非功能性任务覆盖、规格不足的边界情况
- **LOW**：风格／措辞改进、不影响执行顺序的轻微冗余

### 6. 产出精简分析报告

输出 Markdown 报告（不写文件），结构如下：

## 规格分析报告

| ID | 类别 | 严重程度 | 位置 | 摘要 | 建议 |
|----|----------|----------|-------------|---------|----------------|
| A1 | 重复 | HIGH | spec.md:L120-134 | 两条相似需求…… | 合并表述；保留更清晰的一版 |

（每条发现一行；生成以类别首字母为前缀的稳定 ID。）

**覆盖情况汇总表：**

| 需求键 | 是否有任务？ | 任务 ID | 备注 |
|-----------------|-----------|----------|-------|

**章程一致性问题：**（如有）

**未映射的任务：**（如有）

**指标：**

- 需求总数
- 任务总数
- 覆盖率 %（至少有 1 个关联任务的需求占比）
- 歧义数量
- 重复数量
- 严重问题数量

### 7. 给出后续操作

在报告末尾输出一个简短的后续操作块：

- 如果存在 CRITICAL 问题：建议在 `$speckit-implement` 之前解决
- 如果只有 LOW/MEDIUM：用户可以继续，但给出改进建议
- 给出明确的命令建议：例如 "Run $speckit-specify with refinement"、"Run $speckit-plan to adjust architecture"、"Manually edit tasks.md to add coverage for 'performance-metrics'"

### 8. 提供修复方案

询问用户："Would you like me to suggest concrete remediation edits for the top N issues?"（**不要**自动应用这些修改。）

### 9. 检查扩展钩子

报告完成之后，检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取它，查找 `hooks.after_analyze` 键下的条目
- 如果 YAML 无法解析或格式非法，不要静默跳过：告诉用户无法读取 `.specify/extensions.yml`（附上解析器错误），并且没有检查任何钩子，包括其中注册的强制钩子（`optional: false`），然后正常继续
- 过滤掉 `enabled` 显式为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为启用。
- 对每个剩余钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或该字段为 null/空，视为可执行钩子
  - 如果钩子定义了非空的 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现
- 当根据钩子命令名构造命令调用时，把点（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对每个可执行钩子，根据其 `optional` 标志输出以下内容：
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
    输出上述代码块之后，你**必须**真正调用该钩子并等待其结束，才能继续。调用方式与你在本 agent／会话中自行运行该命令的方式相同（实际调用形式可能与上面展示的字面 `{command}` id 不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 方式运行）。仅输出代码块并不会执行钩子。
- 如果没有注册钩子，或 `.specify/extensions.yml` 不存在，静默跳过

## 运行原则

### 上下文效率

- **最少的高信号令牌**：聚焦可操作的发现，而不是面面俱到的文档
- **渐进式披露**：增量加载产物；不要把全部内容倒进分析里
- **令牌高效输出**：发现表最多 50 行；溢出部分做摘要
- **结果确定性**：在无改动的情况下重跑，应产出稳定的 ID 与计数

### 分析准则

- **绝不修改文件**（这是只读分析）
- **绝不臆造缺失章节**（如果不存在，就如实报告）
- **优先处理章程违规**（这些永远是 CRITICAL）
- **用示例而非穷举规则**（引用具体实例，而不是泛泛的模式）
- **优雅地报告零问题**（输出带覆盖统计的成功报告）

## 上下文

$ARGUMENTS
