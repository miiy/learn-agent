# 为了能被发现而编写 SKILL.md

属于 superpowers:writing-skills 的一部分：SKILL.md 模板，
以及如何给技能命名、描述和定大小，好让 agent 能找到它并读它。

## SKILL.md 的结构

**Frontmatter（YAML）：**
- 两个必需的字段：`name` 和 `description`（所有受支持的字段见 [agentskills.io/specification](https://agentskills.io/specification)）
- 总共最多 1024 个字符
- `name`：只用字母、数字和连字符（没有括号、特殊字符）
- `description`：第三人称，**只**描述什么时候使用（**不是**它做什么）
  - 以“Use when...”开头，聚焦于触发条件
  - 包含具体的症状、情境和上下文
  - **绝不概括技能的流程或工作流**（原因见下文的“技能发现优化”）
  - 尽可能保持在 500 个字符以内

```markdown
---
name: Skill-Name-With-Hyphens
description: Use when [具体的触发条件和症状]
---

# 技能名称

## 概述
这是什么？用 1-2 句话写核心原则。

## 何时使用
[如果决定不显而易见，放一张小的行内流程图]

带症状和用例的项目符号列表
什么时候不要使用

## 核心模式（用于技术/模式类）
改动前后的代码对比

## 速查
用表格或项目符号列出常见操作，便于扫读

## 实现
简单模式用行内代码
大块参考内容或可复用工具链接到文件

## 常见错误
会出什么错 + 修正办法

## 实际效果（可选）
具体的结果
```


## 技能发现优化（SDO）

**对发现至关重要：** 未来的 agent 需要**找到**你的技能

### 1. 丰富的描述字段

**目的：** 你的 agent 通过读描述来决定为某个任务加载哪些技能。让它能回答：“我现在该读这个技能吗？”

**格式：** 以“Use when...”开头，聚焦于触发条件

**关键：描述 = 什么时候使用，而不是技能做什么**

描述应当**只**描述触发条件。**不要**在描述里概括技能的流程或工作流。

**为什么这很重要：** 测试表明，当描述概括了技能的工作流时，agent 可能会照着描述去做，而不是去读技能的完整内容。一个写着“任务之间做代码评审”的描述，让某个 agent 只做了**一次**评审，尽管技能的流程图清楚地画着**两次**评审（先规格符合度，再代码质量）。

当描述改成只有“Use when executing implementation plans with independent tasks”（没有工作流摘要）时，agent 就正确地读了流程图，并遵循了两阶段的评审流程。

**这个陷阱：** 概括工作流的描述制造出一条 agent 一定会走的捷径。技能正文就成了 agent 跳过不看的文档。

```yaml
# ❌ 不好：概括了工作流——agent 可能照着它做，而不是去读技能
description: Use when executing plans - dispatches subagent per task with code review between tasks

# ❌ 不好：过程细节太多
description: Use for TDD - write test first, watch it fail, write minimal code, refactor

# ✅ 好：只有触发条件，没有工作流摘要
description: Use when executing implementation plans with independent tasks in the current session

# ✅ 好：只有触发条件
description: Use when implementing any feature or bugfix, before writing implementation code
```

**内容：**
- 用具体的触发条件、症状和情境来表明这个技能适用
- 描述*问题*（竞态条件、行为不一致），而不是*特定语言的症状*（setTimeout、sleep）
- 让触发条件与具体技术无关，除非技能本身就是特定于某种技术的
- 如果技能是特定于某种技术的，就在触发条件里写明
- 用第三人称写（它会被注入系统提示词）
- **绝不概括技能的流程或工作流**

```yaml
# ❌ 不好：太抽象、含糊，没有说明什么时候使用
description: For async testing

# ❌ 不好：第一人称
description: I can help you with async tests when they're flaky

# ❌ 不好：提到了某种技术，但技能并不是特定于它的
description: Use when tests use setTimeout/sleep and are flaky

# ✅ 好：以“Use when”开头，描述问题，没有工作流
description: Use when tests have race conditions, timing dependencies, or pass/fail inconsistently

# ✅ 好：特定于某种技术的技能，带明确的触发条件
description: Use when using React Router and handling authentication redirects
```

### 2. 关键词覆盖

使用 agent 会拿来搜索的词：
- 错误消息：“Hook timed out”“ENOTEMPTY”“race condition”
- 症状：“flaky”“hanging”“zombie”“pollution”
- 同义词：“timeout/hang/freeze”“cleanup/teardown/afterEach”
- 工具：实际的命令、库名、文件类型

### 3. 有描述性的命名

**用主动语态，动词在前：**
- ✅ 用 `creating-skills` 而不是 `skill-creation`
- ✅ 用 `condition-based-waiting` 而不是 `async-test-helpers`

### 4. token 效率（关键）

**问题：** 入门类和被频繁参考的技能会被加载进**每一次**对话。每一个 token 都要计较。

**目标字数：**
- 入门工作流：每个不超过 150 词
- 被频繁加载的技能：总共不超过 200 词
- 其他技能：不超过 500 词（仍然要简洁）

**技巧：**

**把细节挪到工具的帮助信息里：**
```bash
# ❌ 不好：在 SKILL.md 里罗列所有标志
search-conversations supports --text, --both, --after DATE, --before DATE, --limit N

# ✅ 好：指向 --help
search-conversations supports multiple modes and filters. Run --help for details.
```

**使用交叉引用：**
```markdown
# ❌ 不好：重复工作流细节
When searching, dispatch subagent with template...
[20 行重复的指令]

# ✅ 好：引用其他技能
Always use subagents (50-100x context savings). REQUIRED: Use [other-skill-name] for workflow.
```

**压缩示例：**
```markdown
# ❌ 不好：冗长的示例（42 词）
你的人类伙伴：“我们以前在 React Router 里是怎么处理认证错误的？”
你：我来搜索过去的对话，找找 React Router 的认证模式。
[用搜索词派发子 agent：“React Router authentication error handling 401”]

# ✅ 好：精简的示例（20 词）
伙伴：“我们在 React Router 里是怎么处理认证错误的？”
你：搜索中……
[派发子 agent → 综合]
```

**消除冗余：**
- 不要重复交叉引用的技能里已有的内容
- 不要解释从命令本身就能看出来的东西
- 不要为同一个模式放多个示例

**验证：**
```bash
wc -w skills/path/SKILL.md
# 入门工作流：以每个不超过 150 词为目标
# 其他被频繁加载的：以总共不超过 200 词为目标
```

**按你做的事或核心洞见来命名：**
- ✅ `condition-based-waiting` > `async-test-helpers`
- ✅ 用 `using-skills` 而不是 `skill-usage`
- ✅ `flatten-with-flags` > `data-structure-refactoring`
- ✅ `root-cause-tracing` > `debugging-techniques`

**动名词（-ing 形式）很适合用来命名流程：**
- `creating-skills`、`testing-skills`、`debugging-with-logs`
- 主动，描述你正在做的动作

### 5. 交叉引用其他技能

**在编写引用了其他技能的文档时：**

只用技能名，并带上明确的要求标记：
- ✅ 好：`**REQUIRED SUB-SKILL:** Use superpowers:test-driven-development`
- ✅ 好：`**REQUIRED BACKGROUND:** You MUST understand superpowers:systematic-debugging`
- ❌ 不好：`See skills/testing/test-driven-development`（不清楚是不是必需的）
- ❌ 不好：`@skills/testing/test-driven-development/SKILL.md`（强制加载，烧掉上下文）

**为什么不用 @ 链接：** `@` 语法会立即强制加载文件，在你还用不到它们的时候就消耗 20 万以上的上下文。
