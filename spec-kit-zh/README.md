# spec-kit 中文译本（学习版）

> **原文**：`../spec-kit/`，spec-kit **v1.2.2**（`codex` 集成，2026-10-20 由 `specify init` 生成）
> **用途**：只用于阅读学习。**不要**把本目录覆盖回 `spec-kit/` 直接用——原因见下文。
> **范围**：16 个 Markdown 文件（10 个命令技能 + 5 个产物模板 + 1 个项目章程模板）。脚本与 JSON/YAML 配置未译。

---

## 一、为什么另建目录而不是原地翻译

`spec-kit/` 不是一个文档仓库，而是一套**可执行的运行时**：

1. `.agents/skills/*/SKILL.md` 会被 agent 当作提示词加载，`.specify/templates/*.md` 会被 `$speckit-plan`、`$speckit-tasks` 等命令直接读取。原地改成中文会改变命令的实际行为。
2. `.specify/integrations/speckit.manifest.json` 保存了每个安装文件的 sha256；改动文件会让安装清单失效。
3. 将来升级或重跑 `specify init` 会覆盖掉译文。

所以这里做的是**路径一一对应的平行镜像**：左边英文原文，右边中文译本，可以逐文件对照。

---

## 二、目录对照

| 原文路径 | 中文译本 | 是什么 | 对应命令 |
|---|---|---|---|
| `.agents/skills/speckit-constitution/SKILL.md` | 同路径 | 创建／更新项目章程 | `$speckit-constitution` |
| `.agents/skills/speckit-specify/SKILL.md` | 同路径 | 从自然语言描述生成功能规格 | `$speckit-specify` |
| `.agents/skills/speckit-clarify/SKILL.md` | 同路径 | 用最多 5 个问题澄清规格中的模糊点 | `$speckit-clarify` |
| `.agents/skills/speckit-plan/SKILL.md` | 同路径 | 生成技术方案与设计产物 | `$speckit-plan` |
| `.agents/skills/speckit-tasks/SKILL.md` | 同路径 | 生成可执行、带依赖顺序的任务清单 | `$speckit-tasks` |
| `.agents/skills/speckit-analyze/SKILL.md` | 同路径 | 只读分析 spec／plan／tasks 的一致性 | `$speckit-analyze` |
| `.agents/skills/speckit-implement/SKILL.md` | 同路径 | 按 tasks.md 逐条实现 | `$speckit-implement` |
| `.agents/skills/speckit-converge/SKILL.md` | 同路径 | 比对代码与规格，把未完成的工作补成新任务 | `$speckit-converge` |
| `.agents/skills/speckit-checklist/SKILL.md` | 同路径 | 按需求生成自定义质量检查清单 | `$speckit-checklist` |
| `.agents/skills/speckit-taskstoissues/SKILL.md` | 同路径 | 任务转 GitHub issue（**已废弃**） | `$speckit-taskstoissues` |
| `.specify/templates/spec-template.md` | 同路径 | 规格说明模板（产物长什么样） | `$speckit-specify` 使用 |
| `.specify/templates/plan-template.md` | 同路径 | 技术方案模板 | `$speckit-plan` 使用 |
| `.specify/templates/tasks-template.md` | 同路径 | 任务清单模板 | `$speckit-tasks` 使用 |
| `.specify/templates/checklist-template.md` | 同路径 | 检查清单模板 | `$speckit-checklist` 使用 |
| `.specify/templates/constitution-template.md` | 同路径 | 项目章程模板 | `$speckit-constitution` 使用 |
| `.specify/memory/constitution.md` | 同路径 | 当前项目的章程（仍是占位符状态） | 所有命令读取 |

> 本机是 `codex` 集成，命令写作 `$speckit-xxx`；其他集成里也常见 `/speckit.xxx` 或 `/skill:speckit-xxx` 形式，含义相同。

---

## 三、建议阅读顺序

**第 1 步：先看产物，再看流程**（约 10 分钟）

读三个模板，先建立"最终要产出什么"的直觉：

1. `.specify/templates/spec-template.md` —— 规格：用户故事、验收场景、功能需求、成功标准
2. `.specify/templates/plan-template.md` —— 技术方案：技术背景、章程检查、项目结构、复杂度追踪
3. `.specify/templates/tasks-template.md` —— 任务清单：阶段划分、并行标记、依赖顺序

**第 2 步：主链路**（核心，值得逐字读）

4. `speckit-specify` —— 只写 WHAT/WHY，禁止写 HOW；最多 3 个 `[NEEDS CLARIFICATION]`
5. `speckit-clarify` —— 把模糊点变成带选项的问题
6. `speckit-plan` —— 阶段 0 研究、阶段 1 设计与契约；章程检查不过就报错
7. `speckit-tasks` —— 按用户故事切分、标注 `[P]` 并行与依赖

**第 3 步：质量环节**

8. `speckit-analyze` —— 严格只读，输出 50 条以内的分级发现
9. `speckit-checklist` —— 按需求定制的检查清单（"单元测试式"的规格验收）

**第 4 步：执行与收敛**

10. `speckit-implement` —— 按阶段执行、逐条勾选任务
11. `speckit-converge` —— 补齐实现中漏掉的工作

**第 5 步：治理与历史**

12. `speckit-constitution` + `.specify/templates/constitution-template.md` —— 项目原则如何约束后续所有阶段
13. `speckit-taskstoissues` —— 已废弃，读它是为了理解功能演进方向

---

## 四、SDD 主流程与产物

```
$speckit-specify    → specs/NNN-<short-name>/spec.md          要做什么（不写怎么做）
        ↓
$speckit-clarify    → 澄清 spec 中的 [NEEDS CLARIFICATION]
        ↓
$speckit-plan       → plan.md + research.md + data-model.md + contracts/ + quickstart.md
        ↓
$speckit-tasks      → tasks.md（阶段化、可并行、带依赖顺序）
        ↓
$speckit-analyze    → 只读一致性报告（不写文件）
        ↓
$speckit-implement  → 按 tasks.md 逐条实现并勾选
        ↓
$speckit-converge   → 代码 vs 规格的差距 → 追加新任务
```

`.specify/workflows/speckit/workflow.yml`（未译）把这套流程串成一条带评审关卡（gate）的流水线：`specify → 评审 → plan → 评审 → tasks → implement`，拒绝则中止。

---

## 五、翻译约定

**保留英文原样**

- 命令与路径：`$speckit-plan`、`.specify/templates/…`、`specs/003-user-auth`
- 标识符与占位符：`SPECIFY_FEATURE_DIRECTORY`、`SPEC_FILE`、`BRANCH_NAME`、`FR-001`、`SC-001`、`[NEEDS CLARIFICATION]`、`EXECUTE_COMMAND:`、`{extension}`、`{{ inputs.spec }}`
- YAML frontmatter 的键：`name`、`source`、`author`、`compatibility`
- 验收场景的 Given/When/Then 在 `spec-template.md` 中译为「给定／当／则」，但功能需求模板里的英文示例句保留英文（它们是"要检测的措辞模式"）

**翻成中文**

- 正文、列表、表格、HTML 注释（模板里的 `<!-- ACTION REQUIRED -->` 说明）
- 代码块内的自然语言：钩子输出模板、目录树注释、任务示例描述

> 注意：钩子输出模板（`## 扩展钩子`、`命令：`、`EXECUTE_COMMAND:` 那几段）在原文件中是英文，这里已中文化。好处是读起来连贯；代价是它不再与运行时逐字一致——这也是不能覆盖回 `spec-kit/` 的原因之一。

**结构已校验**：16 个文件的代码围栏数量、表格列数、标题层级、行内标识符集合均与原文比对通过。

---

## 六、术语表

| 英文 | 中文 | 备注 |
|---|---|---|
| Spec-Driven Development (SDD) | 规格驱动开发 | 全流程的指导思想 |
| spec / specification | 规格 / 规格说明 | 文件是 `spec.md` |
| plan / implementation plan | 技术方案 / 实现计划 | 文件是 `plan.md`，避免与"计划任务"混淆 |
| tasks | 任务清单 | 文件是 `tasks.md` |
| implement | 实现 | |
| clarify | 澄清 | |
| analyze | 分析 | |
| converge | 收敛 | 代码向规格对齐 |
| checklist | 检查清单 | |
| constitution | 项目章程 | 最高约束，冲突一律 CRITICAL |
| user story | 用户故事 | |
| acceptance scenario | 验收场景 | Given/When/Then |
| success criteria | 成功标准 | 必须可度量、与技术无关 |
| functional requirement | 功能需求 | `FR-###` |
| edge case | 边界情况 | |
| template | 模板 | |
| hook | 钩子 | `before_specify` / `after_implement` |
| extension | 扩展 | 通过 `.specify/extensions.yml` 注册 |
| workflow | 工作流 | |
| integration | 集成 | 如 codex、claude、copilot |
| preset | 预设 | 模板解析栈 |
| placeholder | 占位符 | |
| gate | 评审关卡 | 人工确认后才继续 |
| branch | 分支 | |

---

## 七、与原文的已知差异

1. **钩子输出模板已中文化**（见上文第五节）。
2. **占位符处理不完全统一**：模板里短标识式占位符（`[FEATURE NAME]`、`[DATE]`）保留英文以便识别，描述式占位符（`[初始状态]`、`[具体能力，例如……]`）译成中文。
3. **示例文案保留英文**：如 `spec-template.md` 中成功标准的 "Users can complete checkout in under 3 minutes"、`analyze` 中 `"I'm Groot"` 的转义示例——它们是给模型看的模式，不是叙述。
4. 个别文件在中英文之间保留了空格，措辞风格略有差异；不影响对照阅读。

---

## 八、如何自己核对与更新

```bash
# 逐文件对照
diff -u spec-kit/.specify/templates/spec-template.md spec-kit-zh/.specify/templates/spec-template.md

# 只看结构差异（标题层级）
grep -n '^#' spec-kit/.agents/skills/speckit-plan/SKILL.md
grep -n '^#' spec-kit-zh/.agents/skills/speckit-plan/SKILL.md
```

升级 spec-kit 后，先 `diff` 出原文变更，再只重译变动段落，比整篇重译省事得多。

---

## 九、下一步可以做的

- 翻译 `.specify/workflows/speckit/workflow.yml` 与 `workflow-registry.json`（流程编排，理解 gate 的关键）
- 翻译 `.specify/scripts/bash/*.sh` 的注释（`common.sh` 的路径解析、`create-new-feature.sh` 的编号逻辑）
- 在临时目录跑一遍真实流程：`specify init demo --integration codex`，然后按第三节顺序走一遍，对照译文看每一步产物
