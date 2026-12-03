# Runner

> 调研于 2026-10，不保证是最新的。用它来了解大概情况，然后自己去调研当前的可选项：产品、价格、限制和 beta 状态变化很快。

Runner 是**可丢弃的**：每次运行都在一台崭新的机器上启动，并且不留任何东西。有五种类型可以填上这个槽位。它们的区别主要在于谁拥有 agent 循环、谁拥有机器：

| 类型 | Agent 循环 | 机器 | 同时还能填上 |
| --- | --- | --- | --- |
| CI runner | 你自己的，在 CI 任务之内 | CI 厂商的，或你自己的 | 编排器、可观测性平台 |
| MicroVM API | 你自己的，在编排器里或在 runner 上 | 提供商的 | 无 |
| 捆绑式 agent 平台 | 厂商的 | 厂商的 | 部分编排器、可观测性平台 |
| 自带 worker | 厂商的 | 你自己的 | 部分编排器、可观测性平台 |
| 自己的 VPS 或容器 | 你自己的 | 你自己的 | 无 |

Runner 的选择是按运行来定的：评审运行用便宜的 CI runner，实现者运行用 microVM，这是一种很平常的设计。

## CI runner

每个 CI 任务一个崭新的 VM 或 pod，由 Git 托管平台自己的工作流引擎启动；agent CLI 是任务中的一步。编排器用工作流触发（issue、PR、日程、手动派发）启动一次运行，并发组则防止两次运行同时处理同一张工单。托管 runner 在构造上就是可丢弃的；自托管 runner 则通过一种临时模式做到这一点：每个任务一个 pod，用完即删。按分钟计费。

**何时选它**：Git 托管平台是 GitHub 或 GitLab，并且每个触发都是 Git 托管平台事件或时钟：工作流文件就是编排器，运行页面就是可观测性平台，所以一个产品填上三个槽位。

起点：
- [GitHub Actions](https://docs.github.com/en/actions/reference/limits)：全 GitHub 工厂的默认选择；[定价](https://docs.github.com/en/billing/reference/actions-runner-pricing)。
- [Claude Code GitHub Action](https://code.claude.com/docs/en/github-actions)：把 Claude Code 作为一个工作流步骤。
- [GitLab hosted runners](https://docs.gitlab.com/ci/runners/hosted_runners/linux/)：每个任务一个临时 VM。
- [Actions Runner Controller](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller)：自托管，在用户的 Kubernetes 上每个任务一个临时 pod。

## MicroVM API

一次 SDK 调用在大约一秒内创建一个隔离的 microVM（厂商称之为“沙箱”）；编排器在其中执行命令，或在它里面启动一个 agent CLI。按 vCPU 和 RAM 的使用秒数计费。编排器为每次运行创建一个，结束时杀掉它，并设置一个超时作为兜底。提供商还出售持久化能力（暂停/恢复、快照、磁盘）；工厂把它用作缓存，而把运行之间的记忆保存在工单跟踪器、Git 托管平台和编排器里。

**何时选它**：工厂有自己的编排器（一台服务器、一个队列），并且想要许多短命、并行、无需管理机器的运行。比较时看最长运行时长、并发上限，以及等待模型的时间是否计费：截至 2026-10，Vercel 只对活跃的 CPU 计费，所以在那里等模型的时间几乎免费。

起点：[E2B](https://e2b.dev/pricing)、[Daytona](https://www.daytona.io/pricing)、[Modal Sandboxes](https://modal.com/docs/guide/sandboxes)、[Vercel Sandbox](https://vercel.com/docs/vercel-sandbox/pricing)。

## 捆绑式 agent 平台

自带 runner 的托管编码 agent：厂商为每次运行开通一个崭新的 VM 或容器，在那里运行它自己的 agent 循环，并推送一个分支或 PR。只有分支会留存下来。运行由 Git 托管平台或工单跟踪器里的 @ 提及或指派、一条聊天消息、一个日程或一次 HTTP 调用启动，所以这种平台填上了编排器的大部分；它的对话记录视图填上了可观测性平台。费用折算进席位或订阅，或者按运行收取。

**何时选它**：用户想要最少的活动部件，并且对那家厂商的 agent 感到满意。确认它的触发方式覆盖了用户所用的工单跟踪器。

起点：
- [Claude Code cloud](https://code.claude.com/docs/en/claude-code-on-the-web)，配合[定时任务](https://code.claude.com/docs/en/routines)，用于 cron、API 和 GitHub 事件触发。
- [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)：API 优先；针对某个环境创建一次运行，并以流的方式接收事件。
- [Codex cloud](https://developers.openai.com/codex/cloud)：每个任务一个容器。
- [Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent)：把 issue 指派给 Copilot；它的 runner 是一个 GitHub Actions runner。

## 自带 worker

捆绑式平台保留它的 agent 循环和它的运行队列，但工具调用在用户自己托管的一个 worker 上执行。这个 worker 向外轮询厂商，认领一次运行，执行它，然后退出：与自托管 CI runner 是同一种形状。可丢弃性由用户负责：把 worker 跑在 Kubernetes 或某个 microVM API 之下，让每次运行都得到一块崭新的磁盘。费用是厂商的席位或用量，再加上用户自己的机器。

**何时选它**：用户想要捆绑式 agent，但运行必须能访问私有网络、把数据留在用户的机器上，或者使用定制的硬件。

起点：[Claude Code self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments)、[Cursor self-hosted pool](https://cursor.com/docs/cloud-agent/self-hosted-pool)、[Copilot coding agent on ARC](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment)。

## 自己的 VPS 或容器

一台用户租用或自己运行的机器，每次运行一个崭新的容器（或机器）：机器可能活上好几个月，容器只活一次运行。最长运行时长就是编排器设定的截止时间。可丢弃性来自 `docker run --rm`、一个带 `ttlSecondsAfterFinished: 0` 的 Kubernetes Job，或者结束时销毁机器；每个缓存都放在下一次运行视为可有可无的路径上。费用是固定的月费，或者按运行时的秒数计算。

**何时选它**：运行很长、很稳定或很重，每小时成本是主要因素，或者已经有一台服务器在承载编排器。

起点：[Fly Machines](https://docs.fly.io/machines/overview)（[定价](https://docs.fly.io/about/pricing)）、[Hetzner Cloud](https://www.hetzner.com/cloud/) 加 Docker、[Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)。

## 进一步调研

### 决定这个槽位的问题

手头放着这个工厂的各次运行，让每个候选对照这些问题：

1. **编排器如何启动一个 runner？** 工作流触发、SDK 调用、@ 提及、HTTP 调用，还是由 worker 认领的厂商队列。这与设计已经点名的编排器相配吗？
2. **最长运行时长和并发上限是多少？** 查明默认超时和上限，按套餐档位分别查，再查明到达上限时会发生什么。拿它们对照设计中最长的运行和最繁忙的突发。
3. **成本的形状是怎样的？** 按分钟、按 vCPU 和 RAM 的秒数、只算活跃 CPU、按运行、按席位，还是固定月费。等待模型的时间计不计费？模型 token 是含在价格里还是另算？
4. **可丢弃性是如何实现的？** 默认就是崭新的、一个临时标志，还是靠编排器自己拆除。存在哪些持久化功能，设计能否把它们限制在缓存上？
5. **一次运行能访问到什么？** 私有网络访问、出站防火墙或允许名单、密钥如何到达 runner，以及还有谁能读到它们。
6. **它还能填上哪些别的槽位？** 把它读取的触发算作编排器覆盖，把它的运行页面或对话记录算作可观测性平台覆盖。

### 答案在哪里

- 厂商的**限制或配额页**和**定价页**，而不是落地页。
- 关于创建调用的 **SDK 或 API 参考**：它的超时、生命周期和网络参数。
- 关于防火墙、允许名单和密钥处理的**安全或网络文档**。
- 关于 beta、预览和正式发布状态，以及套餐门槛（Team、Enterprise）的**变更日志或发布说明**。
- 对于 CI runner，Git 托管平台的**计费文档**。

### 什么最容易过时

- **价格和免费额度。** 截至 2026-10，GitHub 已宣布对自托管 runner 按分钟收费，随后又推迟了。
- **Beta、预览和抢先体验状态**，以及哪些套餐解锁某项功能。截至 2026-10，Claude Managed Agents 和 Claude Code self-hosted environments 都处于 beta。
- 各档位的**默认超时和最长运行时长**。
- 捆绑式平台上的**触发集成**：哪些工单跟踪器和聊天工具能启动运行。
- **启动时间**，这些是厂商的说法；要紧的话就自己测。

上面各类型的特性（谁拥有循环、谁拥有机器、它填上哪些槽位）变化得很慢；比起这里任何一个数字，更该相信的是它们。
