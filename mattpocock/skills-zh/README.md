# mattpocock/skills 中文译本（学习版）

> **原文**：`../skills/`，即 [mattpocock/skills](https://github.com/mattpocock/skills) 仓库的 `skills/` 目录，**v1.3.2**（commit `fe3b143`，2026-11-30）
> **用途**：只用于阅读学习。**不要**把本目录覆盖回 `skills/` 直接用——原因见下文。
> **范围**：79 个 Markdown 文件（40 个技能的 `SKILL.md`、它们的配套文档、5 个分类 README）。39 个 `agents/openai.yaml`、3 个 shell 脚本、1 个 `.cjs` 配置未译。
> **版权**：原文作者 Matt Pocock，MIT 许可。许可证文件在上游仓库的根目录（不在 `skills/` 里），所以没有随目录复制进来。

---

## 一、为什么另建目录而不是原地翻译

`skills/` 里每个 `SKILL.md` 都是会被 agent 当作提示词加载的技能说明：

1. frontmatter 的 `name`、`description` 决定技能何时被触发，`disable-model-invocation` 决定它只能由用户输入触发还是模型可以自行调用。改成中文会改变触发行为。
2. 技能之间靠名字互相引用（`/tdd`、`/code-review`、`../retro/SKILL.md`），配套文档则是会被写进用户仓库的种子模板（`docs/agents/*.md`）。
3. 上游更新频繁，原地翻译之后就没办法再和上游做 diff。

所以这里做的是**路径一一对应的平行镜像**：左边英文原文，右边中文译本。译文与原文**行数完全相同**（第 N 行对第 N 行），可以逐行对照。

---

## 二、五个分类

| 目录 | 状态 | 技能数 | 说明 |
|---|---|---|---|
| `engineering/` | 稳定 | 20 | 每天做代码工作用的 |
| `productivity/` | 稳定 | 7 | 通用的工作流工具，不限代码 |
| `in-progress/` | Beta | 9 | 有意公开试用；不在插件里，没有文档页，可能随时变动或消失 |
| `misc/` | 少用 | 4 | 作者留着但很少用，不在插件里推广 |
| `deprecated/` | 空 | 0 | 退役的技能会被直接删除，所以这个分类是空的 |

每个分类下都有一个 `README.md`，是作者对各技能的一句话介绍。

---

## 三、目录对照

路径相对于 `skills/`，译本在 `skills-zh/` 下的相同路径。“调用”一栏：**用户** = 只能由用户输入触发（共 24 个），**模型** = 模型可以自行调用（共 16 个）。命令写作 `/技能名`（Claude Code 的写法）。

### engineering（20 个）

| 原文路径 | 是什么 | 调用 |
|---|---|---|
| `engineering/ask-matt/SKILL.md`（+ `PHASE-BOUNDARIES.md`） | 路由器：问该用哪个技能或流程，附全流程地图；配套的“阶段边界”是一棵决策树（继续 / clear / handoff / 子 agent / compact） | 用户 |
| `engineering/setup-matt-pocock-skills/SKILL.md`（+ `domain.md`、`issue-tracker-github.md`、`issue-tracker-gitlab.md`、`issue-tracker-local.md`、`triage-labels.md`） | 每个仓库运行一次的前置配置：issue 跟踪器、triage 标签、领域文档布局 | 用户 |
| `engineering/grill-with-docs/SKILL.md` | 拷问 + 领域建模的组合入口 | 用户 |
| `engineering/to-spec/SKILL.md` | 把当前对话综合成一份规格并发布到 issue 跟踪器 | 用户 |
| `engineering/to-tickets/SKILL.md` | 把规格拆成带阻塞边的曳光弹工单 | 用户 |
| `engineering/implement/SKILL.md` | 单张工单的实现流程（tdd → code-review） | 用户 |
| `engineering/implement-spec/SKILL.md` | 把工单当作任务图，用并行子 agent 实现整份规格 | 用户 |
| `engineering/tdd/SKILL.md`（+ `tests.md`、`mocking.md`） | 测试驱动开发：什么是好测试、接缝在哪里、反模式、循环的规则 | 模型 |
| `engineering/code-review/SKILL.md` | 标准轴 + 规格轴的双轴评审，含 Fowler 坏味道基线 | 模型 |
| `engineering/pr/SKILL.md`（+ `CREDITS.md`） | PR 正文的写法：摘要可视化、改动前后证据、合并风险 | 模型 |
| `engineering/retro/SKILL.md` | 会话复盘：改进 agent 的环境，而不是代码 | 用户 |
| `engineering/triage/SKILL.md`（+ `AGENT-BRIEF.md`、`OUT-OF-SCOPE.md`） | 让 issue 穿过 triage 角色状态机，产出 agent 简报 | 用户 |
| `engineering/diagnosing-bugs/SKILL.md` | 疑难 bug 的六阶段诊断循环，从搭反馈循环开始 | 模型 |
| `engineering/wayfinder/SKILL.md` | 超大工作的规划：issue 跟踪器上的共享地图 + 决策工单 | 用户 |
| `engineering/improve-codebase-architecture/SKILL.md`（+ `HTML-REPORT.md`） | 扫描可加深之处，出一份 HTML 报告，再拷问选中的那一个 | 用户 |
| `engineering/prototype/SKILL.md`（+ `LOGIC.md`、`UI.md`） | 一次性原型：逻辑演示（单个 HTML）或 UI 变体 | 模型 |
| `engineering/research/SKILL.md` | 后台 agent 对照一手资料做调研，留下带引用的笔记 | 模型 |
| `engineering/domain-modeling/SKILL.md`（+ `GLOSSARY-FORMAT.md`、`ADR-FORMAT.md`） | 领域建模：维护术语表和 ADR | 模型 |
| `engineering/codebase-design/SKILL.md`（+ `DEEPENING.md`、`DESIGN-IT-TWICE.md`） | 深模块词汇：模块、接口、深度、接缝、适配器、杠杆、局部性 | 模型 |
| `engineering/wizard/SKILL.md`（`template.sh` 未译） | 生成交互式 bash 向导，带人完成只有人才能做的步骤 | 模型 |

### productivity（7 个）

| 原文路径 | 是什么 | 调用 |
|---|---|---|
| `productivity/grilling/SKILL.md` | 访谈原语：设计树、轮次、前沿、事实归 agent 而决定归用户 | 模型 |
| `productivity/grill-me/SKILL.md` | 无状态的拷问入口（不在工作目录里时用） | 用户 |
| `productivity/handoff/SKILL.md` | 把当前对话压缩成一份交接文档 | 用户 |
| `productivity/to-questionnaire/SKILL.md` | 把你答不了的决定，变成交给别人的问卷 | 用户 |
| `productivity/wait-what/SKILL.md` | 没看懂上一条消息时，让 agent 补上下文重讲 | 用户 |
| `productivity/teach/SKILL.md`（+ `GLOSSARY-FORMAT.md`、`LEARNING-RECORD-FORMAT.md`、`MISSION-FORMAT.md`、`RESOURCES-FORMAT.md`） | 跨会话的教学工作区：使命、课程、学习记录、参考文档 | 用户 |
| `productivity/writing-for-agents/SKILL.md`（+ `SKILL-MECHANICS.md`） | 为 agent 写文档：上下文指针、两种负载、信息层次、完成标准、引导词、修剪 | 模型 |

### in-progress（9 个）

| 原文路径 | 是什么 | 调用 |
|---|---|---|
| `in-progress/writing-fragments/SKILL.md` | 写作·探索：拷问出写作碎片 | 用户 |
| `in-progress/writing-beats/SKILL.md` | 写作·利用：把素材组装成一段节拍旅程 | 用户 |
| `in-progress/writing-shape/SKILL.md` | 写作·利用：把素材逐段塑形成文章 | 用户 |
| `in-progress/loop-me/SKILL.md` | 拷问出工作流规格（触发、检查点、简报） | 用户 |
| `in-progress/claude-handoff/SKILL.md` | 用 `claude --bg` 把当前对话交给一个后台 agent | 用户 |
| `in-progress/chief-of-staff/SKILL.md` | 参谋长：委派给子 agent，用带日期的 wiki 记住经验 | 用户 |
| `in-progress/setup-ts-deep-modules/SKILL.md`（`dependency-cruiser.config.cjs` 未译） | 用 dependency-cruiser 强制每个包都是深模块 | 用户 |
| `in-progress/perfect-docs/SKILL.md`（+ `examples.md`、`guides.md`、`learn.md`、`links.md`、`reference.md`、`style.md`） | 文档站的目标状态与五项自动化检查 | 模型 |
| `in-progress/software-factory/SKILL.md`（+ `EXAMPLE-TASKS.md`、`TICKET-TRACKERS.md`、`GIT-HOSTS.md`、`RUNNERS.md`、`OBSERVABILITY-PLATFORMS.md`） | 设计软件工厂的共享语言，加四份选型调研 | 用户 |

### misc（4 个）

| 原文路径 | 是什么 | 调用 |
|---|---|---|
| `misc/git-guardrails-claude-code/SKILL.md` | 用 Claude Code 钩子拦截危险的 git 命令 | 模型 |
| `misc/setup-pre-commit/SKILL.md` | Husky + lint-staged + Prettier + 类型检查 + 测试 | 模型 |
| `misc/scaffold-exercises/SKILL.md` | 生成课程练习的目录骨架 | 模型 |
| `misc/migrate-to-shoehorn/SKILL.md` | 把测试里的 `as` 断言迁移到 shoehorn | 模型 |

---

## 四、建议阅读顺序

`ask-matt` 本身就是作者写的“阅读顺序”，下面这条路线是按它的结构排的。

**第 0 步：先看全景**（约 15 分钟）

1. `engineering/README.md`、`productivity/README.md` —— 各技能的一句话介绍
2. `engineering/ask-matt/SKILL.md` —— **最值得先读的一份**：主流程、两条入口匝道、底层的词汇、独立技能
3. `engineering/ask-matt/PHASE-BOUNDARIES.md` —— 阶段之间该继续、clear、handoff、派子 agent 还是 compact

**第 1 步：底层的词汇**（其他技能都建立在这几份之上）

4. `productivity/grilling` —— 访谈原语：设计树、轮次、前沿
5. `engineering/domain-modeling`（+ `GLOSSARY-FORMAT.md`、`ADR-FORMAT.md`）—— 领域语言
6. `engineering/codebase-design`（+ `DEEPENING.md`、`DESIGN-IT-TWICE.md`）—— 深模块的七个术语
7. `productivity/writing-for-agents`（+ `SKILL-MECHANICS.md`）—— 技能本身是怎么写出来的

**第 2 步：主流程，从想法到上线**（核心，值得逐字读）

8. `engineering/grill-with-docs` → `to-spec` → `to-tickets`
9. `engineering/implement`、`implement-spec`
10. `engineering/tdd`（+ `tests.md`、`mocking.md`）、`code-review`、`pr`（+ `CREDITS.md`）
11. `engineering/retro`

**第 3 步：主流程上的绕行与衔接**

12. `engineering/prototype`（+ `LOGIC.md`、`UI.md`）、`research`、`productivity/handoff`

**第 4 步：入口匝道与代码库健康**

13. `engineering/triage`（+ `AGENT-BRIEF.md`、`OUT-OF-SCOPE.md`）
14. `engineering/diagnosing-bugs`、`wayfinder`
15. `engineering/improve-codebase-architecture`（+ `HTML-REPORT.md`）

**第 5 步：前置配置与“只有人能做的事”**

16. `engineering/setup-matt-pocock-skills`（+ 5 份配套文档）
17. `engineering/wizard`

**第 6 步：效率类**

18. `productivity/grill-me` → `to-questionnaire` → `wait-what`
19. `productivity/teach`（+ 4 份格式文档）

**第 7 步：进行中**

20. 写作三部曲：`writing-fragments`（探索）→ `writing-beats`、`writing-shape`（利用）
21. `loop-me` → `claude-handoff` → `chief-of-staff`
22. `setup-ts-deep-modules`、`perfect-docs`（+ 6 份专题文件）、`software-factory`（+ 5 份文档）

**第 8 步：杂项**——4 个小工具，按需浏览。

---

## 五、主流程与技能之间的关系

```
/grill-with-docs ──拷问 + 领域建模──▶ 想法变清晰
        │   问题需要能跑的答案时，绕道 /prototype，靠 /handoff 衔接
        ▼
/to-spec ──▶ 规格（发布到 issue 跟踪器）
        ▼
/to-tickets ──▶ 带阻塞边的曳光弹工单
        ▼
┌─ 单会话：/implement，每张工单一次，做完就 /clear
└─ 多会话：/implement-spec，任务图 + 并行子 agent + 集成分支
        │   两种方式都驱动 /tdd，并以 /code-review 收尾
        ▼
/pr ──▶ PR 正文              /retro ──▶ 改进 agent 的环境，闭环
```

**两条入口匝道**（先汇入主流程，再往下走）：

- `/triage`：别人提的 issue → 分类、验证、拷问 → agent 可直接上手的简报 → `/implement`
- `/diagnosing-bugs`：疑难 bug → 反馈循环 → 假设 → 修复 → 回归测试 → `/retro`
- `/wayfinder`：一个会话装不下的大工作 → 决策工单 → 地图清晰后交给 `/to-spec`

**跑在底层的词汇**：`/domain-modeling`（领域语言）、`/codebase-design`（深模块词汇）。`/tdd`、`/grill-with-docs`、`/improve-codebase-architecture` 都会说这两门语言。

**前置条件**：第一次跑工程流程之前先运行 `/setup-matt-pocock-skills`。

---

## 六、翻译约定

**逐行对应**

- 译文与原文行数相同，第 N 行对第 N 行。空行位置、缩进、列表符号与编号、勾选框、表格列数、代码围栏（``` 及语言标记）全部保留。
- 不合并、不拆分、不省略、不加译者注。

**保留英文原样**

- 技能名与调用形式：`/tdd`、`/to-spec`、`codebase-design`
- 路径、文件名、命令、标识符、环境变量、URL，以及反引号内的一切
- frontmatter 的键；`name`、`disable-model-invocation`、`metadata` 的值
- XML 式标签：`<vertical-slice-rules>`、`<what-to-do>`、`<supporting-info>` 等
- `agent`、`harness`、`runner`、`triage`、`wiki`、`mock`、`lint`，以及 diff、PR、issue、commit、push 这类行业惯用词（与 `spec-kit-zh` 的用法保持一致）
- 被引号括起的触发短语，例如 `"red-green-refactor"`、`'grill'`——它们是模型用来匹配的措辞
- 人名、产品名、公司名

**翻成中文**

- frontmatter 中 `description`、`argument-hint` 的值（保持原来是否带引号）
- 正文、标题、列表、表格、HTML 注释
- 代码块里的自然语言：注释、给人看的提示文字、文档模板里的占位说明。代码本身不动
- 描述性占位符：`<question title>` → `<问题标题>`；标识符式的保留：`<NN>`、`<slug>`

**排版**

- 中文与英文、数字、行内代码之间加一个空格；中文标点紧贴英文，不加空格（与 `spec-kit-zh` 一致）
- 中文语境用全角标点，引号用“”和‘’
- 原文用全大写表示的强调（NOT、IS、Do / Don't）译为加粗
- 原文的 `_斜体_` 如果紧贴中文（会导致 Markdown 不渲染），改用 `*斜体*`

**核对结果**：79 个文件全部通过逐行核对。行数相同；每一行的结构类型（标题层级、列表缩进与编号、表格列数、代码围栏、引用块）一致；行内代码、链接目标、符号（→、←、框线字符、emoji）原样保留；frontmatter 除 `description` / `argument-hint` 外逐字相同；编程语言的代码块里只有注释被翻译。

---

## 七、术语表

| 英文 | 中文 | 备注 |
|---|---|---|
| grill / grilling | 拷问 | 毫不留情地访谈，直到设计树的每个分支都有定论 |
| interview | 访谈 | |
| design tree | 设计树 | 每个决定分叉出挂在它下面的决定 |
| round | 轮 | 一轮把整个前沿问完 |
| frontier | 前沿 | 前提都已确定、现在就能处理的部分 |
| flow | 流程 | 一条穿过若干技能的路径 |
| main flow | 主流程 | 想法 → 上线 |
| on-ramp | 入口匝道 | 汇入主流程的起始处境 |
| router | 路由器 | `ask-matt` |
| primitive | 原语 | `grilling` 是访谈原语 |
| user-invoked / model-invoked | 用户调用 / 模型调用 | |
| phase boundary | 阶段边界 | |
| context window | 上下文窗口 | |
| context pointer | 上下文指针 | |
| context load / cognitive load | 上下文负载 / 认知负载 | |
| progressive disclosure | 渐进式披露 | |
| co-location | 就近放置 | |
| leading word | 引导词 | |
| no-op | 空转指令 | 模型默认就遵守的指令 |
| pruning | 修剪 | |
| single source of truth | 唯一事实来源 | |
| primary source | 一手资料 | |
| paper trail | 书面记录 | |
| handoff | 交接 | |
| subagent / background agent | 子 agent / 后台 agent | |
| spec | 规格 | |
| ticket | 工单 | `/to-tickets` 的产出；`issue` 保留英文 |
| issue tracker / tracker | issue 跟踪器 / 跟踪器 | |
| triage | triage | 保留英文 |
| brief | 简报 | 交给 agent 或子 agent 的任务说明 |
| agent-ready | agent 可直接上手 | |
| tracer bullet | 曳光弹 | |
| vertical slice / horizontal slicing | 垂直切片 / 水平切片 | |
| blocking edge / blocked by | 阻塞边 / 被阻塞于 | |
| task graph | 任务图 | |
| integration branch | 集成分支 | |
| prefactor / wide refactor | 预重构 / 大范围重构 | |
| expand–contract | 展开—收缩 | |
| blast radius | 爆炸半径 | |
| one-way door / two-way door | 单向门 / 双向门 | 合并后能否走回来 |
| judgement call | 判断性决策 | 不是硬性违规 |
| coding standards | 编码标准 | |
| code smell | 坏味道 | Fowler《重构》中译本的译法 |
| retro / retrospective | 复盘 | |
| steering files | 引导文件 | `CLAUDE.md` / `AGENTS.md` 这类 |
| guardrail | 护栏 | |
| feedback loop | 反馈循环 | |
| hypothesis | 假设 | |
| instrument | 插桩 | |
| HITL (human-in-the-loop) | 人在回路 | |
| regression test / performance regression | 回归测试 / 性能退化 | |
| deep module / shallow module | 深模块 / 浅模块 | Ousterhout《软件设计的哲学》的译法 |
| module / interface / implementation | 模块 / 接口 / 实现 | |
| depth | 深度 | |
| seam | 接缝 | Michael Feathers《修改代码的艺术》的译法 |
| adapter / port | 适配器 / 端口 | |
| leverage / locality | 杠杆 / 局部性 | |
| test surface | 测试表面 | |
| stand-in | 替身 | |
| entry point | 入口点 | |
| barrel file | 桶文件 | |
| domain model | 领域模型 | |
| glossary / canonical term | 术语表 / 规范术语 | |
| ADR | ADR | 架构决策记录，保留缩写 |
| ubiquitous language | 通用语言 | DDD 术语 |
| prototype | 原型 | |
| throwaway | 一次性 | |
| wizard | 向导 | |
| raw material | 素材 | |
| explore / exploit | 探索 / 利用 | 写作技能的两个阶段 |
| beat / fragment | 节拍 / 碎片 | |
| ground / grounded | 铺垫 / 已铺垫 | 概念在被使用之前先让读者掌握 |
| prerequisite | 先备知识 | |
| mission | 使命 | `teach` 技能 |
| zone of proximal development | 最近发展区 | |
| learning record | 学习记录 | |
| docs site | 文档站 | |
| home / entry | 归宿 / 条目 | `perfect-docs` |
| learning graph / forward mention | 学习图 / 前置提及 | |
| software factory | 软件工厂 | |
| task / trigger / run / orchestrator | 任务 / 触发器 / 运行 / 编排器 | |
| ticket source | 工单来源 | |
| git host | Git 托管平台 | |
| observability platform | 可观测性平台 | |
| slot | 槽位 | |
| ratchet | 棘轮 | |
| hook | 钩子 | |
| scaffold | 搭建骨架 | |
| explainer | 讲解文 | |

---

## 八、与原文的已知差异

1. **页内锚点链接的目标改成了中文标题的 slug**（8 处，涉及 `wayfinder`、`writing-beats`、`writing-shape`、`teach`、`TICKET-TRACKERS.md`）。标题译成中文后，原来的 `#ticket-types` 在译文里点不动了。
2. **全大写的强调译成了加粗**（7 处），所以这些行的加粗数量比原文多。
3. **写进用户仓库的 `## Agent skills` 块保留了英文小标题**（`setup-matt-pocock-skills`），因为正文用行内代码引用它们（`### Triage labels`）。
4. **部分专有名词保留英文并括注中文**：Fowler 的坏味道名（`Mysterious Name`（神秘命名））、`perfect-docs` 的板块名（Learn / Guides / Reference）。
5. **示例文档已翻译，其中的领域术语保留英文**：`AGENT-BRIEF.md` 的示例简报、两份 `GLOSSARY-FORMAT.md` 的示例术语表（Order、Customer、Hypertrophy）。
6. **未翻译**：`agents/openai.yaml`、`template.sh`、`hitl-loop.template.sh`、`block-dangerous-git.sh`、`dependency-cruiser.config.cjs`。其中 `template.sh` 有不少给人看的英文提示语，读 `wizard` 技能时需要对照原文。

---

## 九、如何自己核对与更新

在 `mattpocock/` 目录下执行：

```bash
# 行数必须两两相同（没有输出 = 全部一致）
for f in $(cd skills && find . -name '*.md' | sort); do
  [ "$(wc -l < "skills/$f")" = "$(wc -l < "skills-zh/$f")" ] || echo "行数不一致: $f"
done

# 逐文件对照
diff -u skills/engineering/tdd/SKILL.md skills-zh/engineering/tdd/SKILL.md

# 只看结构（标题、列表、表格）
grep -n '^#' skills/engineering/wayfinder/SKILL.md
grep -n '^#' skills-zh/engineering/wayfinder/SKILL.md
```

上游更新后，先找出哪些文件变了，再只重译变动的行：

```bash
git clone --depth 5 https://github.com/mattpocock/skills /tmp/skills-upstream
diff -rq /tmp/skills-upstream/skills skills        # 列出有差异的文件
git -C /tmp/skills-upstream log --oneline -5
```

---

## 十、和 spec-kit 对照着看

两者都是“先规格、再任务、后实现”的路子，但形态不同：

| | spec-kit（仓库根目录的 `spec-kit/`） | mattpocock/skills（`../skills/`） |
|---|---|---|
| 形态 | 一整套带脚本的运行时（`specify init`、`.specify/scripts/`、模板） | 可组合的小技能，只有 3 个辅助脚本 |
| 阶段 | specify → clarify → plan → tasks → analyze → implement | grill → to-spec → to-tickets → implement |
| 命令前缀 | `$speckit-xxx`（codex 集成） | `/xxx`（Claude Code 写法） |
| 质量环节 | analyze、checklist、converge（偏文档一致性） | tdd、code-review、diagnosing-bugs（偏代码） |

可以对照阅读的几对：`/to-spec` ↔ `$speckit-specify`，`/to-tickets` ↔ `$speckit-tasks`，`/implement` ↔ `$speckit-implement`。

---

## 十一、下一步可以做的

- 翻译 `engineering/wizard/template.sh` 里的提示语和注释
- 读上游仓库根目录的 `README.md`（“Why These Skills Exist”，解释这套技能为什么存在）、`GLOSSARY.md`、`SCOPE.md`——它们不在 `skills/` 目录里，所以没有复制进来
- 在临时仓库里实际跑一遍 `/setup-matt-pocock-skills` → `/grill-me` → `/to-spec`，对照译文看每一步的产物
