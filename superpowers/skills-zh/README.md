# superpowers/skills 中文译本（学习版）

> **原文**：`../skills/`，即 [obra/superpowers](https://github.com/obra/superpowers) 仓库的 `skills/` 目录，**v7.0.2**（commit `22f0b46`，2026-11-03）
> **用途**：只用于阅读学习。**不要**把本目录覆盖回 `skills/` 直接用——原因见下文。
> **范围**：65 个 Markdown 文件（15 个技能的 `SKILL.md` 及其配套文档），共 8475 行。15 个脚本和示例文件未译（清单见第七节）。
> **版权**：原文作者 Jesse Vincent，MIT 许可。许可证文件在上游仓库的根目录（不在 `skills/` 里），所以没有随目录复制进来。

---

## 一、为什么另建目录而不是原地翻译

`skills/` 是 superpowers 插件的全部技能。每个 `SKILL.md` 都会被 agent 当作提示词加载：

1. frontmatter 的 `name`、`description` 决定技能何时被触发。改成中文会改变触发行为。
2. 技能之间靠名字互相引用（`superpowers:writing-plans`、`superpowers:systematic-debugging`）；配套文档里有不少是会被原样交给子 agent 的提示词模板（`implementer-prompt.md`、`task-reviewer-prompt.md`）。
3. 作者刻意用了一些写法来压制模型的自我辩解：`<EXTREMELY-IMPORTANT>`、`<HARD-GATE>`、`<SUBAGENT-STOP>` 这类标签，全大写的 MUST、NEVER，以及“危险信号”和“自我辩解对照表”。按 `writing-skills` 自己的说法，技能是要拿压力场景测过的；中文版没有测过。
4. 上游更新频繁，原地翻译之后就没办法再和上游做 diff。

所以这里做的是**路径一一对应的平行镜像**：左边英文原文，右边中文译本。译文与原文**行数完全相同**（第 N 行对第 N 行），可以逐行对照。

---

## 二、十五个技能

路径相对于 `skills/`，译本在 `skills-zh/` 下的相同路径。“行数”是该技能目录下全部 Markdown 的行数，用来估计阅读量。

### 入口（1 个）

| 原文路径 | 是什么 | 行数 |
|---|---|---|
| `using-superpowers/SKILL.md`（+ `references/` 7 份） | 规矩只有一条：**先调用相关的技能，再说话、再动手**；另有技能优先级、各 harness 的适配。配套 7 份是各 harness 的工具映射：Claude Code、Codex、Gemini、Antigravity、Hermes、Muse、Pi | 395 |

### 主流程：从想法到实现（3 个）

| 原文路径 | 是什么 | 行数 |
|---|---|---|
| `brainstorming/SKILL.md`（+ `builder-check-prompt.md`、`visual-companion.md`） | 做创造性工作之前先把想法问清楚：摆出几种做法 → 写设计文档（小改动写简短版，项目写完整版）→ 获批 → 才能进计划。配套：构建者检查的子 agent 提示词；可视化伙伴（在浏览器标签页里展示视觉稿和选项） | 638 |
| `writing-plans/SKILL.md` | 把规格写成实现计划：文件结构、任务大小、步骤粒度、每一步该写什么、自查；交接时让人类伙伴选执行方式 | 204 |
| `executing-plans/SKILL.md` | 计划的**内联执行**：你自己当实现者，一个任务一个任务往下做，每个任务走 TDD 并评审，最后做整分支评审 | 323 |
| `subagent-driven-development/SKILL.md`（+ 3 份提示词模板、`references/` 7 份） | **子 agent 驱动开发**（SDD）：每个任务派发一个全新的实现者，再派发一个任务评审者；你只当控制者，手里只有台账。配套：实现者、任务评审者、复审的提示词模板，以及预检、修复循环、处理报告、批量处理、恢复、最终评审、无法从 diff 核实的条目 7 份专题 | 1018 |

### 贯穿全程的纪律（5 个）

| 原文路径 | 是什么 | 行数 |
|---|---|---|
| `test-driven-development/SKILL.md`（+ `writing-good-tests.md`） | TDD：铁律、红-绿-重构、好测试的标准。配套：写好测试的两个原则和变异检查 | 528 |
| `systematic-debugging/SKILL.md`（+ 3 份配套文档） | 系统化调试：先调查再修，四个阶段，一次只改一处。配套：基于条件的等待、纵深防御、根本原因追踪 | 689 |
| `verification-before-completion/SKILL.md` | 声称“完成了、修好了、通过了”之前，必须运行验证命令并确认输出 | 120 |
| `requesting-code-review/SKILL.md`（+ `code-reviewer.md`） | 什么时候请求代码评审、怎么请求。配套：评审者的提示词模板 | 293 |
| `receiving-code-review/SKILL.md` | 怎么接收评审意见：先做技术核实再实现，不表演性地赞同，也不盲目照做；什么时候该反驳 | 205 |

### 分支与工作区（3 个）

| 原文路径 | 是什么 | 行数 |
|---|---|---|
| `using-git-worktrees/SKILL.md` | 开工之前先确保有一个隔离的工作区（原生工具，或 git worktree 兜底） | 167 |
| `finishing-a-development-branch/SKILL.md` | 分支收尾：验证测试 → 探测环境 → 确定基础分支 → 原样呈现选项（本地合并 / 推送并提 PR / 保留分支）→ 执行并清理 | 225 |
| `dispatching-parallel-agents/SKILL.md` | 两个以上互不依赖的任务，同时派发子 agent 并行做 | 167 |

### 写技能（1 个）

| 原文路径 | 是什么 | 行数 |
|---|---|---|
| `writing-skills/SKILL.md`（+ `references/` 7 份） | 写技能：技能类型、目录结构、SKILL.md 怎么写、流程图，以及“像测代码一样测技能”。配套 7 份：`discovery.md`（description 怎么写才会被触发）、`testing-skills-with-subagents.md`、`bulletproofing.md`、`persuasion-principles.md`、`flowcharts.md`、`CLAUDE_MD_TESTING.md`，以及 Anthropic 官方的技能编写最佳做法 `anthropic-best-practices.md`（1150 行） | 2627 |

### 诊断 superpowers（1 个）

| 原文路径 | 是什么 | 行数 |
|---|---|---|
| `diagnosing-superpowers/SKILL.md`（+ `prompts/` 11 份、`references/` 4 份、`templates/` 4 份） | superpowers 的会话跑砸了，诊断为什么：受理问题 → 定位会话 → 按维度派发分析者 → 出报告，必要时提 issue、导出脱敏后的包、找相似的会话 | 876 |

---

## 三、建议阅读顺序

**第 0 步：入口**

1. `using-superpowers/SKILL.md`（65 行）——整套东西的规矩就一句话
2. `using-superpowers/references/` 里你正在用的那个 harness 的那一份（用 Claude Code 就再读 `claude-code-tools.md`）

**第 1 步：主流程的上半段——想清楚，再写计划**

3. `brainstorming/SKILL.md`（+ `builder-check-prompt.md`；`visual-companion.md` 可以先跳过）
4. `writing-plans/SKILL.md`

**第 2 步：两门基本功——主流程的每个任务都要用**

5. `test-driven-development/SKILL.md`（+ `writing-good-tests.md`）——铁律和红-绿-重构
6. `verification-before-completion/SKILL.md`——说“做完了”之前先拿证据

**第 3 步：主流程的下半段——执行计划**

7. `executing-plans/SKILL.md`——先读这个，结构简单：自己当实现者
8. `subagent-driven-development/SKILL.md`——再读这个：控制者只持有台账，实现和评审都交给子 agent。配套 10 份里最值得读的是 `implementer-prompt.md`、`task-reviewer-prompt.md`、`references/fix-loop.md`
9. `requesting-code-review/SKILL.md`（+ `code-reviewer.md`）→ `receiving-code-review/SKILL.md`——评审的两端

**第 4 步：出问题时**

10. `systematic-debugging/SKILL.md`（+ 3 份配套文档）

**第 5 步：分支与环境**

11. `using-git-worktrees/SKILL.md` → `finishing-a-development-branch/SKILL.md`
12. `dispatching-parallel-agents/SKILL.md`

**第 6 步：自己写技能**

13. `writing-skills/SKILL.md`，配套按需读：`discovery.md`、`testing-skills-with-subagents.md`、`bulletproofing.md`、`persuasion-principles.md`、`flowcharts.md`、`CLAUDE_MD_TESTING.md`；`anthropic-best-practices.md` 留到最后当参考资料查

**第 7 步：诊断**

14. `diagnosing-superpowers/SKILL.md`。`prompts/` 的 11 份里，7 个分析维度最值得读：技能时间线、对计划的遵从、重复劳动、磕磕绊绊、质量证据、请求冲突、成本与时间

---

## 四、主流程与技能之间的关系

```
/brainstorming ──摆出做法 → 设计文档 → 获批──▶ /writing-plans ──▶ 实现计划
                                                                        │
                                                 交接时由人类伙伴选执行方式
                                                                        │
                               ┌────────────────────────────────────────┴───────────────────────────────┐
                               ▼                                                                        ▼
               子 agent 驱动：/subagent-driven-development                原生：/executing-plans
               每个任务派发全新的实现者和评审者，                          自己当实现者，
               控制者只持有台账                                           最后另派一位评审者
                               │                                                                        │
                               └────────────────────────────────────────┬───────────────────────────────┘
                                                                        ▼
                              整分支评审 → 只做一轮修复 → /finishing-a-development-branch
```

**两个执行技能怎么选**（`writing-plans` 交接时由人类伙伴定）：

- 想要每个任务后面都有一道评审关卡，或者计划长到后面的任务会跑在压缩过的上下文上——用 `subagent-driven-development`
- harness 没有子 agent 工具，或者人类伙伴选了内联——用 `executing-plans`
- 任务之间耦合得很紧，或者还没有计划——先手动做，或者先回 `brainstorming`

两个执行技能都在当前会话里跑，共用同一种计划工作区和台账，任务之间不停下来等人。

**跑在底层的纪律**：

- `test-driven-development`：实现者的工作方式，两个执行技能的每个任务都按它来
- `systematic-debugging`：步骤的输出和计划的预期不符时调用；代码错了也调用它
- `verification-before-completion`：说“完成”“修好”“通过”之前必须先验证
- `requesting-code-review`：整分支评审用的就是它的 `code-reviewer.md`

**入口的规矩**（`using-superpowers`）：进计划模式之前如果没头脑风暴过，先调 `brainstorming`；多个技能都适用时，流程类技能优先——“做个 X”先 `brainstorming`，“修这个 bug”先 `systematic-debugging`。

**开工之前**：两个执行技能的准备步骤都要有隔离的 worktree（`using-git-worktrees`）。

---

## 五、翻译约定

**逐行对应**

- 译文与原文行数相同，第 N 行对第 N 行。空行位置、缩进、列表符号与编号、勾选框、表格列数、代码围栏（``` 及语言标记）全部保留。
- 不合并、不拆分、不省略、不加译者注。
- 原文有二三十个文件是按约 78 列硬换行排版的（`diagnosing-superpowers/` 下的全部提示词、`writing-good-tests.md`、`codex-tools.md` 等）。为了保住行数，这些文件里的中文句子也在同样的位置断开，所以译文里会出现半句话换行、括号跨行的情况——对着原文的同一行读就对了。

**保留英文原样**

- 技能名与调用形式：`superpowers:writing-plans`、`brainstorming`
- 路径、文件名、命令、标识符、环境变量、URL，以及反引号内的一切
- frontmatter 的键和 `name` 的值
- XML 式标签：`<EXTREMELY-IMPORTANT>`、`<HARD-GATE>`、`<SUBAGENT-STOP>`、`<Dimension>`；MDX 组件 `<Card>`、`<CardGroup>`、`<Note>`、`<Tip>`、`<Warning>` 及其属性
- 状态与结论的记号：`DONE`、`DONE_WITH_CONCERNS`、`NEEDS_CONTEXT`、`BLOCKED`、`ADDRESSED`、`Approved`、`Needs fixes`、`CLEAN`，以及严重级别 `Critical` / `Important` / `Minor`——它们是写进台账、在提示词之间传递的值
- 台账行的格式（反引号里的原样保留），例如 `` `Task <N>: complete (…)` ``、`` `Final: Ruling: <what you decided> — <why> — <what it costs if wrong>` ``
- 单独出现的阶段名 `RED`、`GREEN`、`REFACTOR`；合成词 Red-Green-Refactor 译作“红-绿-重构”
- 脱敏级别的三个值：skeleton / evidence / full
- `agent`、`harness`、`worktree`、`todo`、`frontmatter`、`mock`、`triage`，以及 commit、push、diff、PR、issue 这类行业惯用词（与 `spec-kit-zh`、`mattpocock/skills-zh` 的用法保持一致）
- 用来举例的英文原文：技能 `description` 的好坏示例（“Use when…”）、错误消息、症状词——它们演示的是英文措辞
- 人名、产品名、公司名、论文与书名

**翻成中文**

- frontmatter 中 `description` 的值（15 个技能全部译出；原来带引号的保持带引号，只有 `brainstorming` 一份）
- 正文、标题、列表、表格、HTML 注释
- 代码块里的自然语言：注释、给人看的提示文字、文档模板和计划示例里的说明。代码本身不动
- graphviz 流程图里的节点文字和边上的 yes / no（图的结构、节点 ID、形状和颜色不动）——见第七节
- 描述性占位符：`<location>` → `<位置>`、`<label>` → `<标签>`；标识符式的保留：`<n>`、`<session-id>`、`<base-branch>`

**排版**

- 中文与英文、数字、行内代码之间加一个空格；中文标点紧贴英文，不加空格（与 `spec-kit-zh`、`mattpocock/skills-zh` 一致）
- 中文语境用全角标点，引号用“”和‘’
- 原文用全大写表示的强调（MUST、NEVER、ANY）译为加粗
- 原文的 `_斜体_` 如果紧贴中文（会导致 Markdown 不渲染），改用 `*斜体*`

**核对结果**：65 个文件全部通过逐行核对。行数相同；每一行的结构类型（标题层级、列表缩进与编号、表格列数、代码围栏、引用块）一致；行内代码、链接目标、符号（→、✅、❌、⚠️、框线字符）原样保留；frontmatter 除 `description` 外逐字相同；带语言标记的代码块里，改动的只有注释、HTML 注释和示例里给人看的文字；graphviz 图逐行比较，引号之外的部分完全一致。另外按段落抽查了译文的完整性：最短的 75 段、最长的 22 段和随机的 45 段都逐条对过原文。

---

## 六、术语表

| 英文 | 中文 | 备注 |
|---|---|---|
| human partner | 人类伙伴 | 原文写 your human partner 时；简写 your partner 译作“你的伙伴” |
| skill | 技能 | |
| harness | harness | 保留英文：Claude Code、Codex、Gemini CLI 这些运行技能的环境 |
| instructions file | 指令文件 | `CLAUDE.md` / `AGENTS.md` 这类 |
| subagent | 子 agent | |
| dispatch | 派发 | |
| controller | 控制者 | 持有台账、负责派发的那个会话 |
| coordinator | 协调者 | 请求代码评审时的你 |
| implementer | 实现者 | |
| reviewer | 评审者 | code review 译作“代码评审” |
| analyst | 分析者 | `diagnosing-superpowers` 里按维度读对话记录的子 agent |
| builder | 构建者 | `brainstorming` 的构建者检查 |
| task artifact | 任务工件 | 没有 todo 工具的 harness 上，用来跟踪任务的 markdown 检查清单 |
| brainstorming | 头脑风暴 | 技能名 `brainstorming` 保留英文 |
| approaches | 做法 | 设计文档里摆出来的两三种做法 |
| design doc (short / full) | 设计文档（简短版 / 完整版） | |
| spike | 探路原型 | |
| plan | 计划 | `writing-plans` 的产出 |
| spec | 规格 | |
| task / step | 任务 / 步骤 | |
| subagent-driven / native (inline) | 子 agent 驱动 / 原生（内联） | 交接时的两个执行选项 |
| handoff | 交接 | |
| workspace | 工作区 | 每份计划一个，放台账、简报和评审包 |
| worktree | worktree | 保留英文 |
| base branch | 基础分支 | |
| ledger | 台账 | 控制者的记忆；上下文压缩之后靠它恢复 |
| brief | 简报 | 派发实现者时给的任务说明 |
| ruling | 裁定 | 控制者自己做的决定，记入台账给人类伙伴看 |
| gate | 关卡 | `<HARD-GATE>` 标签本身保留英文 |
| pre-flight scan | 预检扫描 | |
| review package | 评审包 | 交给评审者的 diff 包 |
| fix loop / fix pass / fix wave | 修复循环 / 修复轮 / 修复潮 | |
| re-review (scoped) | 复审（限定范围的） | |
| final / whole-branch review | 最终评审 / 整分支评审 | |
| model tier | 模型档位 | |
| iron law | 铁律 | TDD、调试、验证三个技能各有一条 |
| red-green-refactor | 红-绿-重构 | |
| name the break | 点明要抓住的损坏 | `writing-good-tests.md` 的第一条原则 |
| mutation check | 变异检查 | |
| change detector | 变更探测器 | |
| tautological | 同义反复 | |
| rationalization | 自我辩解 | |
| rationalization table | 自我辩解对照表 | |
| red flags | 危险信号 | |
| pressure scenario / pressure testing | 压力场景 / 压力测试 | |
| loophole | 漏洞 | |
| bulletproof | 无懈可击 | |
| micro-test | 微测试 | |
| root cause | 根本原因 | |
| four phases | 四个阶段 | 根本原因调查 → 模式分析 → 假设与检验 → 实现 |
| stack trace | 堆栈跟踪 | |
| instrumentation | 插桩 | |
| defense-in-depth | 纵深防御 | |
| condition-based waiting | 基于条件的等待 | |
| arbitrary timeout | 武断的超时 | |
| polluter | 污染者 | 弄脏共享状态、让别的测试失败的测试 |
| performative agreement | 表演性的赞同 | |
| push back | 反驳 | |
| problem intake | 问题受理 | |
| case file | 案例文件 | |
| transcript | 对话记录 | |
| compaction | 压缩 | |
| scrub | 脱敏 | |
| scrub audit | 脱敏审计 | |
| bundle | 包 | 脱敏之后导出的会话资料 |
| finding / evidence | 发现 / 证据 | |
| dimension | 维度 | |
| stumbles | 磕磕绊绊 | |
| plan adherence | 对计划的遵从 | |
| repeated work | 重复劳动 | |
| progressive disclosure | 渐进式披露 | `writing-skills` |
| discovery | 被发现 | 让 agent 找到并触发技能；`discovery.md` 的标题译作“为了能被发现而编写 SKILL.md” |

---

## 七、与原文的已知差异

1. **页内锚点链接的目标改成了中文标题的 slug**（5 处，涉及 `antigravity-tools.md`、`gemini-tools.md`、`anthropic-best-practices.md`）。标题译成中文后，原来的 `#task-tracking` 在译文里点不动了。
2. **全大写的强调译成了加粗**（正文 75 行），所以这些行的加粗数量比原文多。
3. **graphviz 流程图里的文字译成了中文**（7 个文件、130 行）。这些图把节点文字直接写成带引号的节点 ID，边上的 yes / no 译成了 是 / 否；节点 ID、形状、颜色、连线逐行比对过，没有改动。用 `render-graphs.js` 渲染译文里的图时，系统要有中文字体。
4. **硬换行的文件里，半句话会在相邻行之间挪动**（见第五节）。每一行的行内代码和链接仍然与原文同一行一致，但同一行上的中英文并不总是逐词对应——对照时以整段为单位。
5. **`anthropic-best-practices.md` 是从 Anthropic 文档站抓下来的 MDX 页面**。标签和属性原样保留，只翻了属性里的 `title` 和正文。文中示例 SKILL.md 的 `description` 值保留英文。
6. **一处上游的标题读起来不通**：`systematic-debugging/SKILL.md` 第 233 行原文是 `your human partner's Signals You're Doing It Wrong`（小写开头、多了一个所有格，看起来是上游批量替换留下的痕迹）。译文按字面译作“你的人类伙伴表明你做错了的信号”。
7. **未翻译**：15 个脚本和示例文件。它们只在 `../skills/` 里，本目录没有对应文件：
   - `brainstorming/scripts/`：`frame-template.html`、`helper.js`、`server.cjs`、`start-server.sh`、`stop-server.sh`
   - `executing-plans/scripts/`：`task-done`、`task-start`
   - `subagent-driven-development/scripts/`：`review-package`、`sdd-repo`、`sdd-workspace`、`task-brief`
   - `systematic-debugging/`：`condition-based-waiting-example.ts`、`find-polluter.sh`
   - `writing-skills/`：`references/graphviz-conventions.dot`、`render-graphs.js`

   脚本里的注释和输出是英文的，读两个执行技能和 `visual-companion.md` 的脚本说明时需要对照原文件。

---

## 八、如何自己核对与更新

在 `superpowers/` 目录下执行：

```bash
# 行数必须两两相同（没有输出 = 全部一致）
for f in $(cd skills && find . -name '*.md' | sort); do
  [ "$(wc -l < "skills/$f")" = "$(wc -l < "skills-zh/$f")" ] || echo "行数不一致: $f"
done

# 逐文件对照
diff -u skills/brainstorming/SKILL.md skills-zh/brainstorming/SKILL.md

# 只看结构（标题、列表、表格）
grep -n '^#' skills/test-driven-development/SKILL.md
grep -n '^#' skills-zh/test-driven-development/SKILL.md
```

上游更新后，先找出哪些文件变了，再只重译变动的行：

```bash
git clone --depth 5 https://github.com/obra/superpowers /tmp/superpowers-upstream
diff -rq /tmp/superpowers-upstream/skills skills        # 列出有差异的文件
git -C /tmp/superpowers-upstream log --oneline -5
```

---

## 九、和 spec-kit、mattpocock/skills 对照着看

三者都是“先想清楚、再写计划、后实现”的路子，但形态不同：

| | spec-kit（`spec-kit/`） | mattpocock/skills（`mattpocock/skills/`） | superpowers（`../skills/`） |
|---|---|---|---|
| 形态 | 一整套带脚本的运行时（`specify init`、`.specify/scripts/`、模板） | 可组合的小技能，按需调用 | 一个插件：15 个技能；入口技能由插件的 `SessionStart` 钩子自动注入 |
| 入口 | `specify init` 之后用 `$speckit-xxx` | `/grill-with-docs` | 每次对话都从 `using-superpowers` 出发 |
| 想清楚 | `$speckit-clarify` | `/grill-with-docs`（拷问 + 领域建模） | `/brainstorming`（做法 → 设计文档） |
| 计划 | `$speckit-plan` → `$speckit-tasks` | `/to-spec` → `/to-tickets` | `/writing-plans` |
| 实现 | `$speckit-implement` | `/implement`、`/implement-spec` | `/executing-plans`、`/subagent-driven-development` |
| 质量环节 | `$speckit-analyze`、`$speckit-checklist`（偏文档一致性） | `/tdd`、`/code-review` | `/test-driven-development`、代码评审两份、`/verification-before-completion` |

可以对照阅读的几对：`/brainstorming` ↔ `/grill-with-docs` ↔ `$speckit-clarify`，`/writing-plans` ↔ `/to-tickets` ↔ `$speckit-tasks`，`/subagent-driven-development` ↔ `/implement-spec` ↔ `$speckit-implement`，`/tdd` ↔ `/test-driven-development`。

对照时值得留意的一点：superpowers 的重点不只在流程怎么组织，还在**让模型在压力下仍然守规矩**——15 个技能里有 8 个带一节“常见的自我辩解”，7 个带“危险信号”清单；`verification-before-completion` 把“做完了”这句话本身当成要验证的对象；`writing-skills` 则专门讲怎么写、怎么测这种技能。

---

## 十、下一步可以做的

- 翻译脚本里的注释和给人看的输出（`scripts/task-start`、`scripts/task-done`、`scripts/sdd-workspace` 等）
- 读上游仓库根目录的 `README.md`、`docs/`、`RELEASE-NOTES.md`——它们不在 `skills/` 目录里，所以没有复制进来
- 在临时仓库里实际跑一遍 `/brainstorming` → `/writing-plans` → `/executing-plans`，对照译文看每一步的产物
- 如果打算真的用中文版技能：先按 `testing-skills-with-subagents.md` 的办法给它做压力测试，再决定
