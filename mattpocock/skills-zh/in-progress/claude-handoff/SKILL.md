---
name: claude-handoff
description: 把当前对话交接给一个全新的后台 agent，由它立刻接手工作。
argument-hint: "下一个会话将用来做什么？"
disable-model-invocation: true
---

写一份当前对话的交接摘要，好让一个全新的 agent 能继续这项工作。把它保存到用户操作系统的临时目录，然后启动一个以它作为提示词的后台 agent：`claude --bg --name "<descriptive name>" -- "$(cat <summary file>)"`。传入文件可以避免 shell 执行摘要里的反引号或展开 `$`。它在当前工作目录启动并立即返回；用户用 `claude agents` 来管理它。

总是传入 `-n`/`--name` 并带一个有描述性的名字（例如 `--name "Fix login bug"`）；它设置在任务列表、会话选择器和终端标题中显示的名称。

在摘要里加一节“建议使用的技能”，写明下一个 agent 应该用 Skill 工具调用哪些技能。

不要重复其他产物（规格、方案、ADR、issue、提交、diff）里已经记录的内容。改为用路径或 URL 引用它们。

涂掉任何敏感信息，例如 API 密钥、密码或个人身份信息，因为这份摘要会成为 agent 的提示词。

如果用户传了参数，就把它们当作对下一个会话重点的描述，并据此调整这份摘要。
