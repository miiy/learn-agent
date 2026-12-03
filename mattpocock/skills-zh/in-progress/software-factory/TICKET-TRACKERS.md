# 工单跟踪器

> 调研于 2026-10，不保证是最新的。用它来了解大概情况，然后自己去调研当前的可选项：产品、价格、限制和 beta 状态变化很快。

工单跟踪器是工厂的人类接口。下面每一种类型都是一个起点：读一读它是什么、工厂在什么时候选它，然后让各个例子对照[进一步调研](#进一步调研)中的问题。

## 各种类型

### 1. Git 托管平台自带的跟踪器

内置于 Git 托管平台的跟踪器，所以工单、分支和 PR 共用一个产品、一套权限模型和一个身份。工厂在规模小、团队已经常驻在该 Git 托管平台上，或者仓库是公开的时候选它。这就是“全部放在 GitHub 上”的设计：Git 托管平台的 CI 不需要任何胶水就能填上编排器槽位。标签是可靠的分发依据，因为状态住在一个单独的看板上。外部开发者就在代码所在的地方提工单；非开发者需要一个账号，所以反馈按钮通过 API 来提交。自托管的 Git 托管平台自带它们的跟踪器。

- [GitHub Issues](https://docs.github.com/en/copilot/concepts/agents/about-third-party-agents)：默认选择；支持把任务指派给 Copilot、Claude 和 Codex 这些 agent。
- [GitLab Issues](https://about.gitlab.com/blog/how-to-use-a-work-item-created-trigger/)：由工作项触发的 Duo Agent Platform 流程。
- [Forgejo](https://forgejo.org/2026-10-release-v17-0/)：自托管，与 Actions 兼容。

待核实：哪些“指派给 agent”的功能仍处于预览阶段、哪些套餐包含它们；原生 agent 是会读后来的评论，还是只读指派时的工单（截至 2026-10，Copilot 只读指派时的工单）。

### 2. 原生支持 agent 的开发跟踪器

面向软件团队的独立 SaaS 跟踪器，把 agent 当作一等受指派者，带有 agent API 和它自己的编码 agent。当排定工作的是产品、客服或设计人员、团队已经常驻其上，或者工厂想要精致的 triage 和规划视图时，就选它。这就是“Linear 工单”设计。状态和工作流是一等的，所以“移到 Ready”是一个干净的触发。agent 显示为应用用户，由人向其委派，运行可以把进度流式写进工单。这里的原生 agent 是所有类型中最深入的，所以它还能部分地填上编排器和 runner 槽位。

- [Linear](https://linear.app/developers/agents)：最贴合 agent 形态的跟踪器。
- [Jira](https://support.atlassian.com/jira-software-cloud/docs/collaborate-on-work-items-with-ai-agents/)：由状态触发的 agent；适合已经在用 Atlassian 的组织。
- [Shortcut](https://www.shortcut.com/help/integrations/using-ai-agents)：把 story 指派给 agent，或在评论中 @ 某 agent。
- [YouTrack](https://www.jetbrains.com/youtrack/)：工作流即代码；可自托管。

待核实：agent API 的状态（截至 2026-10，Linear 的仍是开发者预览）；原生 agent 运行如何计量和定价；agent 席位的成本；agent webhook 的确认截止时间；哪个套餐解锁面向客户的表单；自托管版本的生命周期终止日期。

### 3. 开源开发跟踪器

可以在你自己的基础设施上运行的 Linear 式跟踪器，旁边还有一个云版本。当数据必须留在内部（物理隔离、受监管），或者用户想一边购买、一边阅读并修补跟踪器的源码时，就选它。按状态、标签和自定义属性进行分发的做法与类型 2 大体相同；原生 agent 则更年轻。

- [Plane](https://developers.plane.so/dev-tools/agents/overview)：类 Linear；每个应用各有 bot 用户；agent 在评论中回复。
- [Huly](https://github.com/hcengineering/huly-selfhost)：带双向 GitHub 同步的一体化工作区；是一套运维起来很重的技术栈。
- [OpenProject](https://www.openproject.org/)：成熟、经典的项目管理。

待核实：agent 功能的状态（截至 2026-10，Plane 的仍是 beta）；哪个版本带有访客角色和录入表单；许可证；自托管技术栈的运维成本。

### 4. 通用工作工具

一种工作管理或文档工具，它的数据库或任务列表兼作跟踪器。当它服务于一个已经常驻其上的非工程团队，或者工单大多是内容、运维或调研而非代码时，工厂就选它。表单是它的强项：任何有链接的人都能提工单。分发靠的是灵活的数据库属性，所以每个工厂都要发明自己的 schema。开发者上下文（diff、PR）隔着一次点击，在 Git 托管平台上。只有 SaaS 版。

- [Notion](https://www.notion.com/help/custom-agents)：数据库兼作跟踪器；agent 在数据库变更时触发。
- [Asana](https://asana.com/product/ai/ai-teammates)：AI Teammates 接受被指派的任务。
- [ClickUp](https://clickup.com/brain/cloud-agents)：Cloud Agents 在任务讨论串里交回一个 PR。
- [Trello](https://developer.atlassian.com/cloud/trello/guides/rest-api/webhooks/)：看板和列表；webhook 加 Butler 自动化。

待核实：webhook 的延迟和粒度（截至 2026-10，Notion 会把内容更新打包处理，晚一两分钟才到达）；哪个套餐包含 agent。

### 5. 仓库原生跟踪器

工单以文件形式存放在仓库里（JSONL、Markdown），由 agent 通过 CLI 或 MCP 服务器编辑，并像代码一样合并。当一个开发者在本地驱动 agent、想让计划留在 git 里，或者把它用作真实跟踪器旁边一次运行的工作记忆时，工厂就选它。向 Git 托管平台的推送是唯一的触发，所以编排器要对文件做 diff 才能发现变了什么。身份就是 Git 托管平台的身份。外部提交是一次 commit 或 PR，是所有类型中最弱的，所以一旦有其他人要提工单，工厂就会升级到 Git 托管平台自带的跟踪器。

- [Beads](https://github.com/steveyegge/beads)：带依赖跟踪的 JSONL，这样一次运行就能挑出下一张未阻塞的工单。
- [Backlog.md](https://github.com/MrLesk/Backlog.md)：Markdown 任务，带看板视图和 MCP 服务器。

### 6. 自行构建

工厂自己的应用把工单放在它自己的数据库里，通常与编排器放在一起。这就是“自建跟踪器”设计。当跟踪器*就是*产品本身（一个内部平台、一个面向客户的客服工厂），或者没有任何现成模型合适时，工厂就选它。触发变成函数调用；下面问题中的每一条特性都变成要编写和维护的代码，这正是本技能倾向于购买的原因。一个带 webhook 的 [Airtable](https://airtable.com/developers/web/api/webhooks-overview) 基地，是介于两者之间的半成品。

## 进一步调研

让每个候选对照这些问题。它们决定这个槽位：

- **触发**：哪些工单变更（创建、打标签、状态变动、指派、评论、被提及）会发出编排器能转成一次运行的 webhook 或事件？多快，粒度多细？
- **分发**：一次运行可以读哪些标签、状态或字段来知道自己的种类（探索、实现、返工）？
- **讨论串**：人可以在评论中回复 agent 吗，这条回复会触发下一次运行吗？
- **身份**：有没有 API 加一个 bot 身份，让运行以自己的身份行事，让人能分清 agent 和同事？bot 占不占席位？
- **原生 agent**：工单可以直接指派给 agent 吗？哪些 agent，在哪个套餐上，怎么计量？它读什么：指派时的工单，还是整个讨论串？
- **外部提交**：工单来源或客户如何创建工单：表单、邮件、聊天、API？哪个套餐解锁它？
- **托管**：只有 SaaS，还是可以自托管，许可证是什么？

答案在一手资料里：API 和 webhook 参考文档（事件列表、载荷、投递与重试规则）、agent 或应用开发者文档、定价页和套餐对比表，以及变更日志或发布说明。优先看这些，而不是博客文章和对比网站。

最容易过时的先看：agent 功能及其预览或 beta 状态、agent 的计量与额度价格、agent 和表单的套餐门槛、速率限制，以及自托管版本的收购、关停和生命周期终止日期。webhook 事件列表和分发模型变化得很慢。

## 经久不衰的坑

在依赖它们之前，先核实每一条是否依然成立：

- **GitHub 的 `GITHUB_TOKEN` 陷阱**：用默认的 `GITHUB_TOKEN` 做出的变更不会触发新的工作流运行。一次通过给工单打标签或评论来触发下一次运行的运行，要经由 GitHub App token 来行事。
- **指派时的上下文**：有些原生 agent 只在被指派时读工单，所以后来的上下文要写在 PR 上。
- **agent webhook 期待快速确认**：编排器立即确认，之后再启动运行。
- **通用工作工具里的批量 webhook**到达得晚；需要及时运行的工厂，改为按属性变更触发，或者选另一种类型。
