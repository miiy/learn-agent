## 派发子 agent 需要多 agent 支持

在你的 Codex 配置（`~/.codex/config.toml`）里加上：

```toml
[features]
multi_agent = true
```

这会启用多 agent 工具——像
`dispatching-parallel-agents` 和 `subagent-driven-development` 这样的技能都会用到。
你能拿到哪些工具，取决于你的模型预设所选的多 agent 版本
（目前的预设运行 V2；较旧的运行 V1）。当二者不一致时，
以你实际拿到的工具列表为准，而不是任何表格
——包括这张表。

- **派生：** 给子 agent 一个干净的上下文，用
  `spawn_agent {fork_turns: "none"}`；默认的 `"all"` 会把你
  的整份对话记录复制进子 agent。在 Codex 0.145+ 上，
  `~/.codex/agents/` 下的角色文件会经由 `agent_type` 附着到隔离的 fork 上。
  带完整历史的 fork 接受 `model` 和 `reasoning_effort` 覆盖
  （只有 `agent_type` 在那里会被拒绝）——隔离 fork 是 SDD 的
  默认选择，是为了上下文卫生，而不是因为覆盖需要它。
- **修复轮次：** 用 `followup_task` 重新唤起实现者——它会把你的
  消息送达，触发一轮对话，并且透明地重新加载
  被 harness 换出的子 agent。绝不要以为派生出来的 agent
  不能再次收到消息，就另派一个新的实现者；
  在 V2 上它总是可以收到消息的。
- **生命周期：** V2 没有 `close_agent`。已完成的子 agent 会在
  需要槽位时被自动换出；让它们保持未关闭不花任何代价。
  只有 V1 会话才有 `close_agent`——在那里，
  评审者交回评审结果时就把它关掉，
  每个任务的评审通过后就把对应的实现者关掉。
- **模型名：** 从技能、表格或旧会话里把模型名复制进
  `spawn_agent` 之前，务必对照你当前允许派生的名单核实——
  V2 只接受支持 V2 的预设，
  对其余的会直接报错。

## 等待子 agent

`wait_agent` 是事件订阅，不是轮询：只要子 agent 在邮箱里有了
动作，一次长等待就会立刻醒来，延迟与短等待相同。短超时轮询
什么也换不来，每次轮询却要消耗一次工具调用——以及一次上下文
重复计费。在有测量数据的会话里，大约三分之二的等待调用都是
超时了的短轮询。

- 只要你手头还有本地工作要做，就完全不要等待。
  已完成的子 agent 的最终答案会被推送到你的邮箱，
  随你的下一轮对话一起到达。
- 当你确实空闲、还有子 agent 没完成时，按有界的时段来等待：
  `wait_agent` 配 `timeout_ms` 300000-600000
  （5-10 分钟）。每过一个时段——无论是被唤醒还是超时——发一行状态，运行
  `list_agents`，并追问任何做完了却没有汇报的子 agent。
  永远不要叠加短于五分钟的轮询；
  事件订阅唤醒一个有界时段的速度，
  与唤醒一个短时段一样快。
- 完成邮件无法唤醒空闲的控制者（它被投递时不会触发一轮对话）；
  覆盖这段空闲窗口正是
  `wait_agent` 唯一的职责。一个时段超时了却没有任何动静，
  这是让你去对账的信号，而不是让你把下一个时段缩短。

## 派生时的模型路由

你发出的每一次 `spawn_agent`——包括你自己就是
正在做扇出的子 agent 时——都要设置 `model` **和** `reasoning_effort`，
按你正在执行的技能的“模型选择”规则显式设置。
只设置 `model` 是个陷阱：子 agent 的推理力度会悄悄重置为
该模型的默认值，而不是你的。

请你的人类伙伴加一道机器级别的兜底，写进
`~/.codex/config.toml`，这样任何漏网的派发仍会被路由到
一个经过深思的档位，而不是悄悄继承会话里
最昂贵的模型：

```toml
[agents]
default_subagent_model = "<a mid-tier model from your spawn allowlist>"
default_subagent_reasoning_effort = "medium"
```

## 环境探测

创建 worktree 或收尾分支的技能，在继续之前应当用只读的 git 命令
探测自己所处的环境：

```bash
GIT_DIR=$(cd "$(git rev-parse --git-dir)" 2>/dev/null && pwd -P)
GIT_COMMON=$(cd "$(git rev-parse --git-common-dir)" 2>/dev/null && pwd -P)
BRANCH=$(git branch --show-current)
```

- `GIT_DIR != GIT_COMMON` → 已经在一个链接的 worktree 里（跳过创建）
- `BRANCH` 为空 → 游离的 HEAD（无法在沙箱里建分支/push/提 PR）

各个技能如何使用这些信号，见 `using-git-worktrees` 的第 0 步和 `finishing-a-development-branch`
的第 1 步。

## 在 Codex App 里收尾

当沙箱阻止建分支/push 操作时
（处于外部管理的 worktree 中的游离 HEAD），
agent 会提交全部工作，并告知用户使用 App 的原生控件：

- **“创建分支”**——给分支命名，然后通过 App 界面提交/push/提 PR
- **“交接到本地”**——把工作转移到用户本地的检出目录

agent 仍然可以运行测试、暂存文件，并输出建议的分支名、提交信息和
PR 描述，供用户复制。
