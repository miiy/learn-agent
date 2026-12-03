# 技能编写最佳实践

> 了解如何编写 agent 能够发现并成功使用的有效技能。

好的技能简洁、结构良好，并且经过真实使用的测试。本指南提供实用的编写决策，帮助你写出 agent 能够发现并有效使用的技能。

关于技能如何工作的概念性背景，见[技能概览](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)。

## 核心原则

### 简洁是关键

[上下文窗口](https://platform.claude.com/docs/en/build-with-claude/context-windows)是一项公共资源。你的技能要与 agent 需要知道的其他一切共享上下文窗口，包括：

* 系统提示词
* 对话历史
* 其他技能的元数据
* 用户的实际请求

技能里的 token 并不是每一个都有即时的代价。启动时，只会预加载所有技能的元数据（name 和 description）。agent 只在技能变得相关时才读 SKILL.md，并且只在需要时才读额外的文件。然而，SKILL.md 保持简洁仍然重要：agent 一旦加载了它，每一个 token 都在与对话历史和其他上下文竞争。

**默认假定**：agent 已经非常聪明

只添加 agent 尚不具备的上下文。对每一条信息都质问一番：

* “agent 真的需要这段解释吗？”
* “我能假定 agent 已经知道这个吗？”
* “这一段对得起它的 token 成本吗？”

**好的示例：简洁**（约 50 个 token）：

````markdown  theme={null}
## 提取 PDF 文本

用 pdfplumber 提取文本：

```python
import pdfplumber

with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```
````

**坏的示例：太啰嗦**（约 150 个 token）：

```markdown  theme={null}
## 提取 PDF 文本

PDF（便携式文档格式）文件是一种常见的文件格式，它包含
文本、图片和其他内容。要从 PDF 中提取文本，你需要
使用一个库。有很多库可以用来处理 PDF，但我们
推荐 pdfplumber，因为它易于使用，而且能很好地处理大多数情况。
首先，你需要用 pip 安装它。然后你就可以使用下面的代码……
```

简洁的版本假定 agent 知道 PDF 是什么、库是怎么用的。

### 设定合适的自由度

让具体程度与任务的脆弱性和多变性相匹配。

**高自由度**（基于文字的指令）：

适用于：

* 多种做法都行得通
* 决定取决于上下文
* 靠经验法则来指引做法

示例：

```markdown  theme={null}
## 代码评审流程

1. 分析代码的结构和组织方式
2. 检查有没有潜在的 bug 或边界情况
3. 就可读性和可维护性提出改进建议
4. 核实是否遵循了项目的约定
```

**中等自由度**（伪代码，或带参数的脚本）：

适用于：

* 存在一个首选的模式
* 某些变化是可以接受的
* 配置会影响行为

示例：

````markdown  theme={null}
## 生成报告

使用这个模板，并按需定制：

```python
def generate_report(data, format="markdown", include_charts=True):
    # 处理数据
    # 以指定的格式生成输出
    # 可选地包含可视化
```
````

**低自由度**（具体的脚本，参数很少或没有参数）：

适用于：

* 操作很脆弱、容易出错
* 一致性至关重要
* 必须遵循一个特定的顺序

示例：

````markdown  theme={null}
## 数据库迁移

原封不动地运行这个脚本：

```bash
python scripts/migrate.py --verify --backup
```

不要修改这条命令，也不要添加额外的标志。
````

**类比**：把 agent 想成一个正在探路的机器人：

* **两侧都是悬崖的窄桥**：只有一条安全的路可走。给出具体的护栏和确切的指令（低自由度）。例子：必须按确切顺序运行的数据库迁移。
* **没有危险的开阔地**：许多条路都能通向成功。给出大方向，相信 agent 能找到最好的路线（高自由度）。例子：由上下文决定最佳做法的代码评审。

### 用你打算使用的所有模型来测试

技能是对模型的补充，所以效果取决于底层的模型。用你打算使用这个技能的所有模型来测试它。

**按模型考虑的测试要点**：

* **Claude Haiku**（快速、经济）：技能提供的指导够不够？
* **Claude Sonnet**（均衡）：技能是否清晰、高效？
* **Claude Opus**（推理能力强）：技能有没有过度解释？

对 Opus 完美适用的东西，对 Haiku 可能需要更多细节。如果你打算在多个模型上使用你的技能，就以在所有模型上都表现良好的指令为目标。

## 技能的结构

<Note>
  **YAML Frontmatter**：SKILL.md 的 frontmatter 需要两个字段：

  * `name`——技能的人类可读名称（最多 64 个字符）
  * `description`——用一行描述技能做什么以及什么时候使用它（最多 1024 个字符）

  关于技能结构的完整细节，见[技能概览](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#skill-structure)。
</Note>

### 命名约定

使用一致的命名模式，让技能更容易引用和讨论。我们建议技能名使用**动名词形式**（动词 + -ing），因为这能清楚地描述技能所提供的活动或能力。

**好的命名示例（动名词形式）**：

* “Processing PDFs”（处理 PDF）
* “Analyzing spreadsheets”（分析电子表格）
* “Managing databases”（管理数据库）
* “Testing code”（测试代码）
* “Writing documentation”（编写文档）

**可以接受的替代方案**：

* 名词短语：“PDF Processing”“Spreadsheet Analysis”
* 动作导向：“Process PDFs”“Analyze Spreadsheets”

**避免**：

* 含糊的名字：“Helper”“Utils”“Tools”
* 过于泛泛：“Documents”“Data”“Files”
* 在你的技能集合里模式不一致

一致的命名让以下事情变得更容易：

* 在文档和对话中引用技能
* 一眼看懂一个技能做什么
* 组织多个技能并在其中搜索
* 维护一个专业、内聚的技能库

### 编写有效的描述

`description` 字段让技能能够被发现，它应当既说明技能做什么，也说明什么时候使用它。

<Warning>
  **始终用第三人称写**。描述会被注入系统提示词，人称不一致会导致发现方面的问题。

  * **好：**“Processes Excel files and generates reports”（处理 Excel 文件并生成报告）
  * **避免：**“I can help you process Excel files”
  * **避免：**“You can use this to process Excel files”
</Warning>

**要具体，并包含关键词**。既写明技能做什么，也写明什么时候使用它的具体触发条件/情境。

每个技能恰好有一个 description 字段。描述对技能选择至关重要：agent 用它从可能多达 100 个以上的可用技能中挑出正确的那个。你的描述必须提供足够的细节，让 agent 知道什么时候该选这个技能，而 SKILL.md 的其余部分提供实现的细节。

有效的示例：

**PDF Processing 技能：**

```yaml  theme={null}
description: Extract text and tables from PDF files, fill forms, merge documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
```

**Excel Analysis 技能：**

```yaml  theme={null}
description: Analyze Excel spreadsheets, create pivot tables, generate charts. Use when analyzing Excel files, spreadsheets, tabular data, or .xlsx files.
```

**Git Commit Helper 技能：**

```yaml  theme={null}
description: Generate descriptive commit messages by analyzing git diffs. Use when the user asks for help writing commit messages or reviewing staged changes.
```

避免像这样的含糊描述：

```yaml  theme={null}
description: Helps with documents
```

```yaml  theme={null}
description: Processes data
```

```yaml  theme={null}
description: Does stuff with files
```

### 渐进式披露的模式

SKILL.md 充当一份概览，按需把 agent 指向详细的材料，就像入职指南里的目录一样。关于渐进式披露如何工作的解释，见概览中的[技能如何工作](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

**实用指南：**

* 让 SKILL.md 的正文保持在 500 行以内，以获得最佳性能
* 接近这个上限时，把内容拆到单独的文件里
* 用下面的模式来有效地组织指令、代码和资源

#### 可视化概览：从简单到复杂

一个基本的技能只有一个 SKILL.md 文件，其中包含元数据和指令：

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=87782ff239b297d9a9e8e1b72ed72db9" alt="Simple SKILL.md file showing YAML frontmatter and markdown body" data-og-width="2048" width="2048" data-og-height="1153" height="1153" data-path="images/agent-skills-simple-file.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=280&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=c61cc33b6f5855809907f7fda94cd80e 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=560&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=90d2c0c1c76b36e8d485f49e0810dbfd 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=840&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=ad17d231ac7b0bea7e5b4d58fb4aeabb 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=1100&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=f5d0a7a3c668435bb0aee9a3a8f8c329 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=1650&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=0e927c1af9de5799cfe557d12249f6e6 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-simple-file.png?w=2500&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=46bbb1a51dd4c8202a470ac8c80a893d 2500w" />

随着技能的增长，你可以捆绑额外的内容，agent 只在需要时才加载它们：

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=a5e0aa41e3d53985a7e3e43668a33ea3" alt="Bundling additional reference files like reference.md and forms.md." data-og-width="2048" width="2048" data-og-height="1327" height="1327" data-path="images/agent-skills-bundling-content.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=280&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=f8a0e73783e99b4a643d79eac86b70a2 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=560&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=dc510a2a9d3f14359416b706f067904a 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=840&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=82cd6286c966303f7dd914c28170e385 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=1100&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=56f3be36c77e4fe4b523df209a6824c6 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=1650&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=d22b5161b2075656417d56f41a74f3dd 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-bundling-content.png?w=2500&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=3dd4bdd6850ffcc96c6c45fcb0acd6eb 2500w" />

完整的技能目录结构可能长这样：

```
pdf/
├── SKILL.md              # 主指令（被触发时加载）
├── FORMS.md              # 表单填写指南（按需加载）
├── reference.md          # API 参考（按需加载）
├── examples.md           # 用法示例（按需加载）
└── scripts/
    ├── analyze_form.py   # 实用脚本（被执行，而不是被加载）
    ├── fill_form.py      # 表单填写脚本
    └── validate.py       # 校验脚本
```

#### 模式 1：带参考文件的高层指南

````markdown  theme={null}
---
name: PDF Processing
description: Extracts text and tables from PDF files, fills forms, and merges documents. Use when working with PDF files or when the user mentions PDFs, forms, or document extraction.
---

# PDF Processing

## 快速开始

用 pdfplumber 提取文本：
```python
import pdfplumber
with pdfplumber.open("file.pdf") as pdf:
    text = pdf.pages[0].extract_text()
```

## 高级功能

**表单填写**：完整指南见 [FORMS.md](FORMS.md)
**API 参考**：所有方法见 [REFERENCE.md](REFERENCE.md)
**示例**：常见模式见 [EXAMPLES.md](EXAMPLES.md)
````

agent 只在需要时才加载 FORMS.md、REFERENCE.md 或 EXAMPLES.md。

#### 模式 2：按领域组织

对于涉及多个领域的技能，按领域组织内容，以避免加载无关的上下文。当用户询问销售指标时，agent 只需要读与销售相关的 schema，而不是财务或营销数据。这样能让 token 用量保持在低位，上下文保持聚焦。

```
bigquery-skill/
├── SKILL.md（概览与导航）
└── reference/
    ├── finance.md（收入、计费指标）
    ├── sales.md（商机、销售管道）
    ├── product.md（API 使用情况、功能）
    └── marketing.md（营销活动、归因）
```

````markdown SKILL.md theme={null}
# BigQuery 数据分析

## 可用的数据集

**财务**：收入、ARR、计费 → 见 [reference/finance.md](reference/finance.md)
**销售**：商机、销售管道、客户 → 见 [reference/sales.md](reference/sales.md)
**产品**：API 使用情况、功能、采用率 → 见 [reference/product.md](reference/product.md)
**营销**：营销活动、归因、邮件 → 见 [reference/marketing.md](reference/marketing.md)

## 快速搜索

用 grep 查找具体的指标：

```bash
grep -i "revenue" reference/finance.md
grep -i "pipeline" reference/sales.md
grep -i "api usage" reference/product.md
```
````

#### 模式 3：按条件给出的细节

展示基础内容，链接到高级内容：

```markdown  theme={null}
# DOCX 处理

## 创建文档

新文档用 docx-js。见 [DOCX-JS.md](DOCX-JS.md)。

## 编辑文档

简单的编辑，直接修改 XML。

**修订模式**：见 [REDLINING.md](REDLINING.md)
**OOXML 细节**：见 [OOXML.md](OOXML.md)
```

agent 只在用户需要这些功能时才读 REDLINING.md 或 OOXML.md。

### 避免深层的嵌套引用

当文件是从其他被引用的文件里再被引用时，agent 可能只部分地读取它们。遇到嵌套的引用时，agent 可能会用 `head -100` 这样的命令来预览内容，而不是读完整的文件，结果是信息不完整。

**让引用距离 SKILL.md 只有一层深**。所有参考文件都应当从 SKILL.md 直接链接，以确保 agent 在需要时读到的是完整的文件。

**坏的示例：太深**：

```markdown  theme={null}
# SKILL.md
见 [advanced.md](advanced.md)……

# advanced.md
见 [details.md](details.md)……

# details.md
这里才是真正的信息……
```

**好的示例：一层深**：

```markdown  theme={null}
# SKILL.md

**基本用法**：[SKILL.md 里的指令]
**高级功能**：见 [advanced.md](advanced.md)
**API 参考**：见 [reference.md](reference.md)
**示例**：见 [examples.md](examples.md)
```

### 用目录来组织较长的参考文件

对于超过 100 行的参考文件，在顶部放一份目录。这能确保 agent 即使只是部分读取来预览，也能看到可用信息的完整范围。

**示例**：

```markdown  theme={null}
# API 参考

## 目录
- 认证与设置
- 核心方法（创建、读取、更新、删除）
- 高级功能（批量操作、webhook）
- 错误处理模式
- 代码示例

## 认证与设置
...

## 核心方法
...
```

然后 agent 就可以读完整的文件，或者按需跳到具体的小节。

关于这种基于文件系统的架构如何实现渐进式披露的细节，见下文进阶部分中的[运行时环境](#运行时环境)一节。

## 工作流与反馈循环

### 对复杂任务使用工作流

把复杂的操作拆成清晰、按顺序排列的步骤。对于特别复杂的工作流，提供一份检查清单，让 agent 可以把它复制到自己的回复里，并随着进展逐项勾选。

**示例 1：研究综合工作流**（用于不含代码的技能）：

````markdown  theme={null}
## 研究综合工作流

复制这份检查清单，并跟踪你的进度：

```
研究进度：
- [ ] 第 1 步：读完所有源文档
- [ ] 第 2 步：识别关键主题
- [ ] 第 3 步：交叉核对各项论断
- [ ] 第 4 步：创建结构化的摘要
- [ ] 第 5 步：核实引用
```

**第 1 步：读完所有源文档**

逐一查看 `sources/` 目录里的每份文档。记下主要论点和支撑证据。

**第 2 步：识别关键主题**

在各来源之间寻找模式。哪些主题反复出现？各来源在哪里一致、在哪里有分歧？

**第 3 步：交叉核对各项论断**

对每一条主要论断，核实它确实出现在源材料中。记下每个要点由哪个来源支撑。

**第 4 步：创建结构化的摘要**

按主题组织你的发现。包括：
- 主要论点
- 来自各来源的支撑证据
- 相冲突的观点（如果有）

**第 5 步：核实引用**

检查每条论断都引用了正确的源文档。如果引用不完整，回到第 3 步。
````

这个示例展示了工作流如何应用于不需要代码的分析任务。检查清单模式适用于任何复杂的多步骤流程。

**示例 2：PDF 表单填写工作流**（用于含代码的技能）：

````markdown  theme={null}
## PDF 表单填写工作流

复制这份检查清单，每完成一项就勾掉一项：

```
任务进度：
- [ ] 第 1 步：分析表单（运行 analyze_form.py）
- [ ] 第 2 步：创建字段映射（编辑 fields.json）
- [ ] 第 3 步：校验映射（运行 validate_fields.py）
- [ ] 第 4 步：填写表单（运行 fill_form.py）
- [ ] 第 5 步：核实输出（运行 verify_output.py）
```

**第 1 步：分析表单**

运行：`python scripts/analyze_form.py input.pdf`

这会提取表单字段及其位置，并保存到 `fields.json`。

**第 2 步：创建字段映射**

编辑 `fields.json`，为每个字段添加值。

**第 3 步：校验映射**

运行：`python scripts/validate_fields.py fields.json`

在继续之前修掉所有校验错误。

**第 4 步：填写表单**

运行：`python scripts/fill_form.py input.pdf fields.json output.pdf`

**第 5 步：核实输出**

运行：`python scripts/verify_output.py output.pdf`

如果核实不通过，回到第 2 步。
````

清晰的步骤能防止 agent 跳过关键的校验。检查清单帮助你 和 agent 跟踪多步骤工作流的进度。

### 实现反馈循环

**常见的模式**：运行校验器 → 修掉错误 → 重复

这个模式能大幅提高输出质量。

**示例 1：遵守风格指南**（用于不含代码的技能）：

```markdown  theme={null}
## 内容审查流程

1. 按照 STYLE_GUIDE.md 中的指南起草你的内容
2. 对照检查清单审查：
   - 检查术语是否一致
   - 核实示例遵循了标准格式
   - 确认所有必需的章节都在
3. 如果发现了问题：
   - 记下每个问题，并注明具体的小节
   - 修改内容
   - 再次对照检查清单审查
4. 只在所有要求都满足时才继续
5. 定稿并保存文档
```

这展示了用参考文档而不是脚本实现的校验循环模式。这里的“校验器”是 STYLE\_GUIDE.md，agent 通过阅读和比较来执行检查。

**示例 2：文档编辑流程**（用于含代码的技能）：

```markdown  theme={null}
## 文档编辑流程

1. 在 `word/document.xml` 上做你的编辑
2. **立即校验**：`python ooxml/scripts/validate.py unpacked_dir/`
3. 如果校验不通过：
   - 仔细查看错误消息
   - 修掉 XML 里的问题
   - 再次运行校验
4. **只在校验通过时才继续**
5. 重新打包：`python ooxml/scripts/pack.py unpacked_dir/ output.docx`
6. 测试输出的文档
```

校验循环能及早抓住错误。

## 内容准则

### 避免时效性信息

不要包含会过时的信息：

**坏的示例：有时效性**（会变得不正确）：

```markdown  theme={null}
如果你是在 2025 年 8 月之前做这件事，就用旧 API。
2025 年 8 月之后，就用新 API。
```

**好的示例**（使用“旧模式”一节）：

```markdown  theme={null}
## 当前做法

使用 v2 API 端点：`api.example.com/v2/messages`

## 旧模式

<details>
<summary>旧版 v1 API（已于 2025-08 废弃）</summary>

v1 API 用的是：`api.example.com/v1/messages`

这个端点已不再受支持。
</details>
```

“旧模式”一节提供了历史背景，又不会把主要内容弄得杂乱。

### 使用一致的术语

选定一个术语，并在整个技能中一直使用它：

**好——一致**：

* 始终用“API endpoint”
* 始终用“field”
* 始终用“extract”

**坏——不一致**：

* “API endpoint”“URL”“API route”“path”混着用
* “field”“box”“element”“control”混着用
* “extract”“pull”“get”“retrieve”混着用

一致性帮助 agent 理解并遵循指令。

## 常见模式

### 模板模式

为输出格式提供模板。让严格程度与你的需要相匹配。

**对于严格的要求**（比如 API 响应或数据格式）：

````markdown  theme={null}
## 报告结构

**始终**使用这个确切的模板结构：

```markdown
# [分析标题]

## 执行摘要
[对关键发现的一段话概述]

## 关键发现
- 发现 1，附支撑数据
- 发现 2，附支撑数据
- 发现 3，附支撑数据

## 建议
1. 具体可行的建议
2. 具体可行的建议
```
````

**对于灵活的指导**（当因地制宜是有用的时候）：

````markdown  theme={null}
## 报告结构

下面是一个合理的默认格式，但请根据分析运用你的最佳判断：

```markdown
# [分析标题]

## 执行摘要
[概述]

## 关键发现
[根据你的发现调整各个小节]

## 建议
[针对具体情境量身定制]
```

按具体分析类型的需要调整各个小节。
````

### 示例模式

对于输出质量依赖于看到示例的技能，像在普通的提示里一样提供输入/输出对：

````markdown  theme={null}
## 提交信息格式

按照这些示例生成提交信息：

**示例 1：**
输入：用 JWT 令牌添加了用户认证
输出：
```
feat(auth): implement JWT-based authentication

Add login endpoint and token validation middleware
```

**示例 2：**
输入：修复了报告里日期显示错误的 bug
输出：
```
fix(reports): correct date formatting in timezone conversion

Use UTC timestamps consistently across report generation
```

**示例 3：**
输入：更新了依赖并重构了错误处理
输出：
```
chore: update dependencies and refactor error handling

- Upgrade lodash to 4.17.21
- Standardize error response format across endpoints
```

遵循这种风格：type(scope): 简短描述，然后是详细的说明。
````

比起只有描述，示例能帮助 agent 更清楚地理解想要的风格和详细程度。

### 条件化工作流模式

引导 agent 走过决策点：

```markdown  theme={null}
## 文档修改工作流

1. 确定修改的类型：

   **创建新内容？** → 遵循下面的“创建工作流”
   **编辑现有内容？** → 遵循下面的“编辑工作流”

2. 创建工作流：
   - 使用 docx-js 库
   - 从零构建文档
   - 导出为 .docx 格式

3. 编辑工作流：
   - 解包现有文档
   - 直接修改 XML
   - 每次改动后都校验
   - 完成后重新打包
```

<Tip>
  如果工作流变得很大，或者步骤很多、很复杂，可以考虑把它们挪到单独的文件里，并告诉 agent 根据手头的任务去读相应的文件。
</Tip>

## 评估与迭代

### 先建立评估

**在编写大段文档之前先建立评估。** 这能确保你的技能解决的是真实的问题，而不是把想象出来的问题写成文档。

**评估驱动的开发：**

1. **找出缺口**：不带技能，让 agent 在有代表性的任务上运行。把具体的失败或缺失的上下文记录下来
2. **创建评估**：构建三个检验这些缺口的场景
3. **建立基线**：测量 agent 在没有技能时的表现
4. **写最少的指令**：写到刚好足以弥补缺口并通过评估
5. **迭代**：执行评估，与基线比较，然后改进

这种方法确保你解决的是实际的问题，而不是在预判一些可能永远不会出现的需求。

**评估的结构：**

```json  theme={null}
{
  "skills": ["pdf-processing"],
  "query": "提取这个 PDF 文件里的所有文本，并保存到 output.txt",
  "files": ["test-files/document.pdf"],
  "expected_behavior": [
    "用合适的 PDF 处理库或命令行工具成功地读取 PDF 文件",
    "提取文档中所有页面的文本内容，不漏掉任何一页",
    "把提取出的文本以清晰、可读的格式保存到名为 output.txt 的文件"
  ]
}
```

<Note>
  这个示例展示了一个带简单测试准则的数据驱动评估。我们目前没有提供运行这些评估的内置方式。用户可以创建自己的评估系统。评估是你衡量技能有效性的事实来源。
</Note>

### 与 agent 一起迭代地开发技能

最有效的技能开发过程要有 agent 本身的参与。与一个实例（“agent A”）合作，创建一个将被其他实例（“agent B”）使用的技能。agent A 帮助你设计和完善指令，而 agent B 在真实任务中测试它们。这之所以行得通，是因为底层模型既理解如何编写有效的 agent 指令，也理解 agent 需要什么信息。

**创建新技能：**

1. **不带技能完成一个任务**：用普通的提示方式与 agent A 一起把一个问题做完。在工作过程中，你会自然地提供上下文、解释偏好、分享流程性的知识。留意你反复提供的是哪些信息。

2. **找出可复用的模式**：完成任务之后，找出你提供的哪些上下文对将来的类似任务会有用。

   **示例**：如果你做完了一次 BigQuery 分析，你可能会提供过表名、字段定义、过滤规则（比如“始终排除测试账号”），以及常见的查询模式。

3. **请 agent A 创建一个技能**：“创建一个技能，把我们刚用的这套 BigQuery 分析模式记下来。要包含表 schema、命名约定，以及过滤测试账号的规则。”

   <Tip>
     现代 agent 原生就理解技能的格式和结构。你不需要特殊的系统提示词，也不需要一个“编写技能”的技能来获得创建技能方面的帮助。只要请 agent 创建一个技能，它就会生成结构正确、带有合适 frontmatter 和正文的 SKILL.md 内容。
   </Tip>

4. **审查是否简洁**：检查 agent A 有没有添加不必要的解释。可以说：“把关于胜率是什么的解释删掉——agent 已经知道那个了。”

5. **改进信息架构**：请 agent A 更有效地组织内容。比如：“把它重新组织一下，让表 schema 放在一个单独的参考文件里。我们以后可能会加更多的表。”

6. **在类似的任务上测试**：让 agent B（一个加载了这个技能的全新实例）在相关的用例上使用这个技能。观察 agent B 是否找到了正确的信息、正确地应用了规则，并成功地完成了任务。

7. **根据观察来迭代**：如果 agent B 很吃力或漏掉了什么，带着具体情况回到 agent A 那里：“agent 使用这个技能的时候，忘了按第四季度的日期进行过滤。我们要不要加一节关于日期过滤模式的说明？”

**在已有技能上迭代：**

改进技能时，同样的分层模式会继续下去。你在以下几件事之间交替：

* **与 agent A 合作**（帮助完善技能的专家）
* **用 agent B 测试**（使用这个技能来做真实工作的 agent）
* **观察 agent B 的行为**，并把洞见带回给 agent A

1. **在真实的工作流中使用技能**：给 agent B（已加载技能）真实的任务，而不是测试场景

2. **观察 agent B 的行为**：记下它在哪里吃力、在哪里成功，或者做出了意料之外的选择

   **观察示例**：“当我请 agent B 出一份区域销售报告时，它写出了查询，却忘了过滤掉测试账号，尽管技能里提到了这条规则。”

3. **回到 agent A 那里做改进**：分享当前的 SKILL.md，并描述你观察到的情况。可以问：“我注意到当我请 agent B 出区域报告时，它忘了过滤测试账号。技能里提到了过滤，但也许写得不够醒目？”

4. **审查 agent A 的建议**：agent A 可能会建议重新组织内容，让规则更醒目；或者使用更强硬的语言，比如用“必须过滤”代替“始终过滤”；或者重构工作流一节。

5. **应用改动并测试**：用 agent A 的改进更新技能，然后让 agent B 在类似的请求上再次测试

6. **根据使用情况重复**：随着你遇到新的场景，继续这个观察—完善—测试的循环。每一次迭代都是根据 agent 的真实行为而不是假设来改进技能。

**收集团队反馈：**

1. 与队友分享技能，并观察他们的使用情况
2. 问一问：技能在预期的时候触发了吗？指令清楚吗？缺了什么？
3. 吸收反馈，补上你自己的使用模式中的盲点

**这种方法为什么有效**：agent A 理解 agent 的需要，你提供领域专业知识，agent B 通过真实使用暴露出缺口，而迭代完善是根据观察到的行为而不是假设来改进技能。

### 观察 agent 如何在技能中穿行

在迭代技能时，留意 agent 在实践中究竟是如何使用它们的。注意：

* **意料之外的探索路径**：agent 读文件的顺序出乎你的意料吗？这可能说明你的结构不像你以为的那么直观
* **漏掉的关联**：agent 没有跟着指向重要文件的引用走吗？你的链接可能需要更明确、更醒目
* **对某些小节的过度依赖**：如果 agent 反复读同一个文件，考虑一下这些内容是不是应该放进主 SKILL.md
* **被无视的内容**：如果 agent 从不访问某个捆绑的文件，它可能是多余的，或者在主指令里提示得不够清楚

根据这些观察而不是假设来迭代。技能元数据中的 'name' 和 'description' 尤其关键。agent 在决定要不要针对当前任务触发技能时，用的就是它们。确保它们清楚地描述了技能做什么，以及什么时候该使用它。

## 要避免的反模式

### 避免 Windows 风格的路径

在文件路径中始终使用正斜杠，即使在 Windows 上也一样：

* ✓ **好**：`scripts/helper.py`、`reference/guide.md`
* ✗ **避免**：`scripts\helper.py`、`reference\guide.md`

Unix 风格的路径在所有平台上都能用，而 Windows 风格的路径在 Unix 系统上会出错。

### 避免提供太多选项

除非有必要，否则不要摆出多种做法：

````markdown  theme={null}
**坏的示例：选择太多**（令人困惑）：
“你可以用 pypdf，或者 pdfplumber，或者 PyMuPDF，或者 pdf2image，或者……”

**好的示例：给出一个默认做法**（并留一条退路）：
“用 pdfplumber 提取文本：
```python
import pdfplumber
```

对于需要 OCR 的扫描版 PDF，改用 pdf2image 配合 pytesseract。”
````

## 进阶：带可执行代码的技能

下面各节关注的是包含可执行脚本的技能。如果你的技能只使用 markdown 指令，跳到[有效技能的检查清单](#有效技能的检查清单)。

### 解决问题，而不是踢皮球

为技能编写脚本时，要处理错误情况，而不是把问题踢给 agent。

**好的示例：明确地处理错误：**

```python  theme={null}
def process_file(path):
    """处理一个文件，如果它不存在就创建它。"""
    try:
        with open(path) as f:
            return f.read()
    except FileNotFoundError:
        # 创建带默认内容的文件，而不是失败
        print(f"File {path} not found, creating default")
        with open(path, 'w') as f:
            f.write('')
        return ''
    except PermissionError:
        # 提供替代方案，而不是失败
        print(f"Cannot access {path}, using default")
        return ''
```

**坏的示例：踢给 agent：**

```python  theme={null}
def process_file(path):
    # 直接失败，让 agent 自己去想办法
    return open(path).read()
```

配置参数也应当有依据、有文档，以避免“巫毒常数”（Ousterhout 定律）。如果你自己都不知道正确的值，agent 又怎么来确定它？

**好的示例：自我说明：**

```python  theme={null}
# HTTP 请求通常在 30 秒内完成
# 更长的超时是为慢速连接留出的余量
REQUEST_TIMEOUT = 30

# 重试三次在可靠性与速度之间取得平衡
# 大多数间歇性的失败在第二次重试时就已解决
MAX_RETRIES = 3
```

**坏的示例：魔法数字：**

```python  theme={null}
TIMEOUT = 47  # 为什么是 47？
RETRIES = 5   # 为什么是 5？
```

### 提供实用脚本

即使你的 agent 自己能写脚本，现成的脚本也有它的优势：

**实用脚本的好处：**

* 比生成的代码更可靠
* 节省 token（不需要把代码放进上下文）
* 节省时间（不需要生成代码）
* 确保多次使用之间的一致性

<img src="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=4bbc45f2c2e0bee9f2f0d5da669bad00" alt="Bundling executable scripts alongside instruction files" data-og-width="2048" width="2048" data-og-height="1154" height="1154" data-path="images/agent-skills-executable-scripts.png" data-optimize="true" data-opv="3" srcset="https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=280&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=9a04e6535a8467bfeea492e517de389f 280w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=560&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=e49333ad90141af17c0d7651cca7216b 560w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=840&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=954265a5df52223d6572b6214168c428 840w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=1100&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=2ff7a2d8f2a83ee8af132b29f10150fd 1100w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=1650&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=48ab96245e04077f4d15e9170e081cfb 1650w, https://mintcdn.com/anthropic-claude-docs/4Bny2bjzuGBK7o00/images/agent-skills-executable-scripts.png?w=2500&fit=max&auto=format&n=4Bny2bjzuGBK7o00&q=85&s=0301a6c8b3ee879497cc5b5483177c90 2500w" />

上图展示了可执行脚本如何与指令文件协同工作。指令文件（forms.md）引用脚本，agent 可以执行它，而不必把它的内容加载进上下文。

**重要的区分**：在你的指令里写明 agent 应该：

* **执行脚本**（最常见）：“运行 `analyze_form.py` 来提取字段”
* **把它当作参考来读**（对于复杂的逻辑）：“字段提取算法见 `analyze_form.py`”

对于大多数实用脚本，首选的是执行，因为它更可靠、更高效。脚本执行如何工作的细节，见下文的[运行时环境](#运行时环境)一节。

**示例：**

````markdown  theme={null}
## 实用脚本

**analyze_form.py**：从 PDF 中提取所有表单字段

```bash
python scripts/analyze_form.py input.pdf > fields.json
```

输出格式：
```json
{
  "field_name": {"type": "text", "x": 100, "y": 200},
  "signature": {"type": "sig", "x": 150, "y": 500}
}
```

**validate_boxes.py**：检查有没有重叠的边界框

```bash
python scripts/validate_boxes.py fields.json
# 返回：“OK”，或者列出冲突
```

**fill_form.py**：把字段值应用到 PDF 上

```bash
python scripts/fill_form.py input.pdf fields.json output.pdf
```
````

### 使用视觉分析

当输入可以被渲染成图片时，让 agent 对它们做分析：

````markdown  theme={null}
## 表单布局分析

1. 把 PDF 转换成图片：
   ```bash
   python scripts/pdf_to_images.py form.pdf
   ```

2. 分析每一页的图片，识别出表单字段
3. agent 可以用视觉直接看到字段的位置和类型
````

<Note>
  在这个示例中，你需要自己编写 `pdf_to_images.py` 脚本。
</Note>

agent 的视觉能力有助于理解布局和结构。

### 创建可核实的中间输出

当 agent 执行复杂的开放式任务时，它们可能会犯错。“计划—校验—执行”模式能及早抓住错误：让 agent 先以一种结构化的格式创建一份计划，在执行之前先用脚本校验这份计划。

**示例**：设想你让 agent 根据一张电子表格更新 PDF 里的 50 个表单字段。没有校验的话，它可能引用并不存在的字段、创建相互冲突的值、漏掉必填的字段，或者错误地应用更新。

**解决方案**：使用上面展示的工作流模式（PDF 表单填写），但增加一个中间文件 `changes.json`，在应用改动之前先校验它。工作流变成：分析 → **创建计划文件** → **校验计划** → 执行 → 核实。

**这个模式为什么有效：**

* **及早抓住错误**：校验在改动被应用之前就发现问题
* **机器可核实**：脚本提供客观的核实
* **计划可回退**：agent 可以对计划反复迭代，而不碰原始文件
* **调试清晰**：错误消息指向具体的问题

**何时使用**：批量操作、破坏性的改动、复杂的校验规则、高风险的操作。

**实现提示**：让校验脚本多说一些，给出具体的错误消息，比如“Field 'signature\_date' not found. Available fields: customer\_name, order\_total, signature\_date\_signed”，以帮助 agent 修好问题。

### 包依赖

技能运行在代码执行环境中，带有一些平台特有的限制：

* **claude.ai**：可以从 npm 和 PyPI 安装包，也可以从 GitHub 仓库拉取
* **Anthropic API**：没有网络访问，也不能在运行时安装包

在 SKILL.md 中列出必需的包，并在[代码执行工具文档](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool)中核实它们是可用的。

### 运行时环境

技能运行在一个带文件系统访问、bash 命令和代码执行能力的代码执行环境中。关于这种架构的概念性解释，见概览中的[技能架构](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#the-skills-architecture)。

**这对你的技能编写有什么影响：**

**agent 如何访问技能：**

1. **元数据预加载**：启动时，所有技能 YAML frontmatter 中的 name 和 description 会被加载进系统提示词
2. **文件按需读取**：agent 在需要时用它们的文件读取工具从文件系统访问 SKILL.md 和其他文件
3. **脚本高效执行**：实用脚本可以通过 bash 执行，而不必把它们的完整内容加载进上下文。只有脚本的输出消耗 token
4. **大文件没有上下文惩罚**：参考文件、数据或文档在被真正读到之前不消耗上下文 token

* **文件路径很重要**：agent 像浏览文件系统一样在你的技能目录里穿行。使用正斜杠（`reference/guide.md`），不要用反斜杠
* **给文件起有描述性的名字**：用能表明内容的名字：`form_validation_rules.md`，而不是 `doc2.md`
* **为便于发现而组织**：按领域或功能来搭建目录结构
  * 好：`reference/finance.md`、`reference/sales.md`
  * 坏：`docs/file1.md`、`docs/file2.md`
* **捆绑全面的资源**：包含完整的 API 文档、丰富的示例、大型数据集；在被访问之前没有上下文惩罚
* **确定性的操作优先用脚本**：编写 `validate_form.py`，而不是让 agent 去生成校验代码
* **把执行意图写清楚**：
  * “运行 `analyze_form.py` 来提取字段”（执行）
  * “提取算法见 `analyze_form.py`”（当作参考来读）
* **测试文件访问模式**：用真实的请求测试，核实 agent 能在你的目录结构里穿行

**示例：**

```
bigquery-skill/
├── SKILL.md（概览，指向参考文件）
└── reference/
    ├── finance.md（收入指标）
    ├── sales.md（销售管道数据）
    └── product.md（使用情况分析）
```

当用户询问收入时，agent 读 SKILL.md，看到对 `reference/finance.md` 的引用，然后调用 bash 只读那一个文件。sales.md 和 product.md 文件仍然留在文件系统里，在需要之前消耗的上下文 token 为零。正是这种基于文件系统的模型实现了渐进式披露。agent 可以在其中穿行，并精确地选择加载每个任务所需要的内容。

关于技术架构的完整细节，见技能概览中的[技能如何工作](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

### MCP 工具引用

如果你的技能使用 MCP（Model Context Protocol）工具，始终使用完全限定的工具名，以避免“找不到工具”的错误。

**格式**：`ServerName:tool_name`

**示例：**

```markdown  theme={null}
使用 BigQuery:bigquery_schema 工具来获取表 schema。
使用 GitHub:create_issue 工具来创建 issue。
```

其中：

* `BigQuery` 和 `GitHub` 是 MCP 服务器名
* `bigquery_schema` 和 `create_issue` 是这些服务器内的工具名

没有服务器前缀的话，agent 可能找不到这个工具，在有多个 MCP 服务器可用时尤其如此。

### 避免假定工具已经安装

不要假定包是可用的：

````markdown  theme={null}
**坏的示例：假定了已经安装**：
“用 pdf 库来处理这个文件。”

**好的示例：对依赖写得很明确**：
“安装必需的包：`pip install pypdf`

然后使用它：
```python
from pypdf import PdfReader
reader = PdfReader("file.pdf")
```”
````

## 技术说明

### YAML frontmatter 的要求

SKILL.md 的 frontmatter 需要 `name`（最多 64 个字符）和 `description`（最多 1024 个字符）两个字段。完整的结构细节见[技能概览](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#skill-structure)。

### token 预算

让 SKILL.md 的正文保持在 500 行以内，以获得最佳性能。如果你的内容超出了这个上限，用前面描述的渐进式披露模式把它拆到单独的文件里。架构细节见[技能概览](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#how-skills-work)。

## 有效技能的检查清单

分享技能之前，核实：

### 核心质量

* [ ] 描述具体，并包含关键词
* [ ] 描述既写明了技能做什么，也写明了什么时候使用它
* [ ] SKILL.md 的正文在 500 行以内
* [ ] 额外的细节放在单独的文件里（如果需要）
* [ ] 没有时效性信息（或者放在“旧模式”一节里）
* [ ] 全篇术语一致
* [ ] 示例具体，而不是抽象的
* [ ] 文件引用只有一层深
* [ ] 恰当地使用了渐进式披露
* [ ] 工作流有清晰的步骤

### 代码与脚本

* [ ] 脚本解决问题，而不是踢给 agent
* [ ] 错误处理明确、有帮助
* [ ] 没有“巫毒常数”（所有值都有依据）
* [ ] 必需的包已在指令中列出，并核实为可用
* [ ] 脚本有清晰的文档
* [ ] 没有 Windows 风格的路径（全部使用正斜杠）
* [ ] 对关键操作有校验/核实步骤
* [ ] 对质量攸关的任务包含了反馈循环

### 测试

* [ ] 至少创建了三个评估
* [ ] 用 Haiku、Sonnet 和 Opus 测试过
* [ ] 用真实的使用场景测试过
* [ ] 吸收了团队的反馈（如果适用）

## 下一步

<CardGroup cols={2}>
  <Card title="Agent Skills 入门" icon="rocket" href="https://platform.claude.com/docs/en/agents-and-tools/agent-skills/quickstart">
    创建你的第一个技能
  </Card>

  <Card title="在 Claude Code 中使用技能" icon="terminal" href="https://code.claude.com/docs/en/skills">
    在 Claude Code 中创建和管理技能
  </Card>

  <Card title="通过 API 使用技能" icon="code" href="https://platform.claude.com/docs/en/build-with-claude/skills-guide">
    以编程方式上传并使用技能
  </Card>
</CardGroup>
