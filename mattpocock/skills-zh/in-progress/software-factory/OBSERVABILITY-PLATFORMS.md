# 可观测性平台

> 调研于 2026-10，不保证是最新的。用它来了解大概情况，然后自己去调研当前的可选项：产品、价格、限制和 beta 状态变化很快。

这份材料用来给可观测性平台槽位的填充定向，或者帮你决定有意留空。各种类型按**人需要在一次运行内部看到什么**来划分：它的日志、它的 agent 追踪（每次模型调用和工具调用各为一个 span），或者把这份追踪与用户系统的其余部分连在一起。自托管还是 SaaS 这条线，横切过后三种类型。当运行应当根据平台看到的东西采取行动时，就把平台变成一个工单来源：由监控提交工单，由运行来读。

## Runner 如何接入

每种类型都通过五种钩子之一接收数据。填充槽位时，在产品旁边写明用的是哪种钩子。

- **Harness OTel**：由 agent harness 自己导出 OpenTelemetry。Claude Code 和 Claude Agent SDK 接受 `CLAUDE_CODE_ENABLE_TELEMETRY=1` 加上 `OTEL_*` 变量，提示词和工具输出需要显式开启；Codex CLI 接受 `config.toml` 里的一个 `[otel]` 块。（[Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/observability)、[Claude Code](https://code.claude.com/docs/en/monitoring-usage)、[Codex config](https://developers.openai.com/codex/config-advanced)）
- **平台推送**：由模型平台替你发送追踪，就像 Claude Managed Agents 把追踪发往 Claude Console 里设置的 OTLP 目的地那样。（[Claude docs](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)）
- **SDK 封装**：在 runner 的代码里加一个调用，比如 LangSmith 的 `configure_claude_agent_sdk()`。
- **钩子插件**：一个 Claude Code 钩子在每次 Stop 时读取会话记录并把它发送出去，Langfuse 的 Claude Code 插件就是这样。
- **网关**：runner 的模型 base URL 指向一个记录日志的代理。runner 代码为零，但它只看得到模型调用：harness 内部的工具调用仍然不可见。

OpenTelemetry 是共同的传输通道：harness OTel 和平台推送都能落到任何 OTLP 后端。GenAI 语义约定（`invoke_agent`、`chat`、`execute_tool` 等 span）还在沉淀之中，所以要有 span 名称发生变动的心理准备。（[OTel GenAI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans)）

## 类型 1：无（runner 或编排器产品已经显示得够多）

**它是什么**：人在 runner 或编排器本来就展示的地方读每次运行：CI 运行页面、沙箱控制台、作为运行产物保存下来的 agent 对话记录。不需要构建任何钩子，runner 能自托管多彻底它就能自托管多彻底，并且费用与 runner 捆绑在一起。

**工厂何时选它**：一天没几次运行，一个人盯着，要回答的问题是“它失败了吗，打印了什么？”大多数工厂都从这里起步，等到需要跨运行搜索、每次运行的 token 或成本汇总，或者比 runner 保留时间更长的留存时，再从中成长出去。

**起点**：[GitHub Actions run logs](https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization)、[E2B sandbox logs and metrics](https://e2b.dev/docs)、[Daytona sandbox telemetry](https://www.daytona.io/docs/en/observability/otel-collection/)、[OpenAI Agents SDK traces](https://openai.github.io/openai-agents-python/tracing/)。沙箱产品常常把同样的数据经由 OTLP 转发出去，这就是通向类型 2 的路径。

**待核实**：各个 runner 产品的保留天数；有些沙箱保留得非常少（Daytona：3 天，截至 2026-10）。

## 类型 2：LLM 与 agent 追踪平台

**它是什么**：围绕 agent 追踪构建的后端：每次运行是一棵模型调用和工具调用组成的树，带有 token 成本、提示词和会话，上面通常还有评估和数据集。

**工厂何时选它**：人要就许多次运行追问“agent 为什么那样做？”；一次复盘运行或人要比较不同的运行；token 花费需要按运行汇总。自托管一个开源的，可以让对话记录留在内部。

**这一类型的特性**：接受 harness OTel、SDK 封装或钩子插件，通常也接受平台推送。按量计费，而 agent 运行的 span 很多（每次工具调用一个 span），所以要按运行而不是按请求来做预算。

**起点**：[Langfuse](https://langfuse.com/pricing) 和 [Arize Phoenix](https://phoenix.arize.com)（开源，可自托管）、[LangSmith](https://www.langchain.com/pricing-langsmith)、[Braintrust](https://www.braintrust.dev/pricing)。

**待核实**：免费档的限制、计费单位（trace、span、unit 还是 GB；Braintrust 在 2026-03 改成了 GB）、哪个档位解锁自托管，以及当前的归属方。

## 类型 3：通用 APM 与日志后端

**它是什么**：用户已有的可观测性技术栈（面向每个服务的日志、指标、分布式追踪），再加上一个 agent 或 LLM 视图。

**工厂何时选它**：团队已经在为它付费；运行需要与应用自身的追踪连接起来（Agent SDK 会传播 `TRACEPARENT`，所以一次运行嵌套在它调用者的追踪之内）；或者某个监控类工单来源已经在从它那里读取数据。

**这一类型的特性**：harness OTel 直接连到厂商的 OTLP 端点。按 GB、事件或主机定价，所以工厂的用量在已有的账单上只是零头，而在新开的账单上则是个意外。

**起点**：[Datadog Agent Observability](https://www.datadoghq.com/product/llm-observability/)、[Grafana Cloud](https://grafana.com/pricing/)、[Honeycomb](https://www.honeycomb.io/pricing)、[SigNoz](https://signoz.io/pricing/)（开源）。

**待核实**：agent 视图是正式版还是预览版、哪些 harness 有配置指南，以及免费档的额度。

## 类型 4：带请求日志的 LLM 网关

**它是什么**：位于 runner 与模型提供商之间的一个代理，记录每个请求和响应，同时提供路由、密钥、预算和缓存。

**工厂何时选它**：用户想要按运行的支出上限，或者想让多个 runner 共用一个密钥库，日志功能随之而来；或者 harness 自己没有导出功能。它只看得到模型调用，所以要针对工具调用把它与类型 2 或 3 搭配使用。

**起点**：[LiteLLM Proxy](https://docs.litellm.ai/docs/proxy/logging)（开源，把日志转发到 Langfuse 或 OTel）、[Portkey](https://portkey.ai/pricing)。

**待核实**：SaaS 版是否按请求计费，以及产品是否仍在积极开发（Helicone 在一次收购之后进入了维护模式，截至 2026-10）。

## 进一步调研

让每个候选对照决定这个槽位的这些问题：

1. **runner 或编排器已经显示得够多了吗？** 把人需要的东西（跨运行搜索、按运行的成本、留存）与运行页面或沙箱控制台给出的东西相比较。这里答“是”，就意味着有意留空。
2. **agent harness 如何导出追踪？** 查明 harness 支持五种钩子中的哪一种，再看产品接受哪一种。确认工具调用是作为 span 到达的，以及提示词和工具输出是否需要显式开启。
3. **它可以自托管吗？** 许可证、哪个档位允许、以及它运行在什么之上。当对话记录必须留在内部时，这是决定性的。
4. **成本的形状是怎样的？** 计费单位、免费档，以及在每次工具调用一个 span 的前提下对每次运行的估算，再乘以每天的运行次数。
5. **留存时间有多长？** 各档位保留的天数，对照运行出问题时人会往回看多远。

**答案在哪里**：厂商的定价页（单位、档位、留存）；厂商针对具体 harness 的集成文档；harness 自己的监控文档（它导出什么、哪些标志是 beta）；OpenTelemetry 的 GenAI 语义约定；产品的仓库，用于了解许可证和发布活动；厂商的变更日志或博客，用于了解归属方的变化。

**什么最容易过时**：免费档的限制和价格；beta 和预览标志（Claude Code 追踪导出、Console 平台推送、厂商的 agent 视图）；归属与维护状态；计费单位；保留天数；GenAI 的 span 名称。
