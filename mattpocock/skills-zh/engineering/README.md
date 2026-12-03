# 工程

我每天做代码工作时会用到的技能。

## 用户调用

只有当你亲自输入时才能触达（Claude Code：`disable-model-invocation: true`；Codex：`agents/openai.yaml` 里的 `policy.allow_implicit_invocation: false`）。

- **[ask-matt](./ask-matt/SKILL.md)**：问问哪个技能或流程适合你眼下的情况。它是本仓库里用户调用技能的路由器。
- **[grill-with-docs](./grill-with-docs/SKILL.md)**：一场拷问，同时构建你项目的领域模型：打磨术语，并就地更新 `GLOSSARY.md` 和 ADR。
- **[triage](./triage/SKILL.md)**：让 issue 穿过一台由 triage 角色构成的状态机。
- **[improve-codebase-architecture](./improve-codebase-architecture/SKILL.md)**：扫描代码库寻找可加深之处，以可视化 HTML 报告的形式呈现，然后对你选中的那一项进行拷问。
- **[setup-matt-pocock-skills](./setup-matt-pocock-skills/SKILL.md)**：为工程技能配置本仓库（issue 跟踪器、triage 标签、领域文档布局）。每个仓库运行一次。
- **[to-spec](./to-spec/SKILL.md)**：把当前对话变成一份规格，并发布到 issue 跟踪器。
- **[to-tickets](./to-tickets/SKILL.md)**：把任何方案、规格或对话拆成一组曳光弹工单，每张工单都声明自己的阻塞边：在本地文件中以文本表达，或在真实跟踪器上以原生的阻塞链接表达。
- **[implement](./implement/SKILL.md)**：实现一份规格或一组工单所描述的工作，在事先约定的接缝处驱动 `/tdd`，并在提交之前以 `/code-review` 收尾。
- **[implement-spec](./implement-spec/SKILL.md)**：在一条集成分支上实现整份规格。把工单当作任务图来处理，在就绪前沿上并行运行负责实现的子 agent 以获得最大并发，最后以 `/code-review` 收尾。
- **[wayfinder](./wayfinder/SKILL.md)**：把一大块工作（大到一次 agent 会话装不下）规划成 issue 跟踪器上的一张共享地图，由决策工单组成，逐个解决，直到通往目的地的路清晰为止。
- **[retro](./retro/SKILL.md)**：在一次会话结束后，针对编码 agent 的环境（导航、自动化检查、编码标准、引导文件、工具链）提出改进建议，最严重的排在最前。

## 模型调用

模型或用户都可以触达（用丰富的触发措辞，让模型能够主动选用它们）。

- **[prototype](./prototype/SKILL.md)**：做一个一次性的原型来回答某个设计问题：针对状态/逻辑，是单个可分享的 HTML 文件；针对 UI，则是几个可切换的变体。

- **[diagnosing-bugs](./diagnosing-bugs/SKILL.md)**：针对疑难 bug 和性能退化的、有纪律的诊断循环：搭一个能在这个 bug 上变红的反馈循环 → 最小化 → 提出假设 → 插桩 → 修复 → 回归测试。
- **[research](./research/SKILL.md)**：对照高可信度的一手资料调研某个问题，并把结论写成仓库里一份带引用的 Markdown 文件；以后台 agent 的方式运行。
- **[tdd](./tdd/SKILL.md)**：测试驱动开发，采用红-绿-重构循环。一次一个垂直切片地构建功能或修复 bug。
- **[domain-modeling](./domain-modeling/SKILL.md)**：主动构建并打磨项目的领域模型：质疑术语，用场景做压力测试，并就地更新 `GLOSSARY.md` 和 ADR。
- **[codebase-design](./codebase-design/SKILL.md)**：设计深模块时共享的纪律与词汇：小接口、干净的接缝、可通过接口测试。
- **[code-review](./code-review/SKILL.md)**：对自某个固定点以来的 diff 做双轴评审：**标准**轴（它是否遵循本仓库的编码标准，外加一份 Fowler 坏味道基线？）和**规格**轴（它是否忠实地实现了作为来源的 issue/规格？），以并行子 agent 的方式运行。
- **[pr](./pr/SKILL.md)**：PR 正文应该有的样子：一段摘要，用能让改动一目了然的最小可视化来呈现；能证明它可行的改动前后证据；以及一个合并风险判断（单向门还是双向门，外加爆炸半径）。
- **[wizard](./wizard/SKILL.md)**：生成一个交互式 bash 向导，带领人一步步完成只有人才能执行的步骤：开通基础设施、配置凭据或 CI 密钥、走一遍不熟悉的第三方控制台，或者执行一次性的迁移或切换。
