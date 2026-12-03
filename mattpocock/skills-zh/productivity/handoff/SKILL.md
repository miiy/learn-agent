---
name: handoff
description: 把当前对话压缩成一份交接文档，好让另一个 agent 接手。
argument-hint: "下一个会话将用来做什么？"
disable-model-invocation: true
---

写一份交接文档，总结当前对话，好让一个全新的 agent 能继续这项工作。保存到用户操作系统的临时目录（`$TMPDIR`，否则 `/tmp`；Windows 上是 `%TEMP%`）——而不是当前工作区。

在文档里加一节“建议使用的技能”，写明下一个 agent 应该用 Skill 工具调用哪些技能。

不要重复其他产物（规格、方案、ADR、issue、提交、diff）里已经记录的内容。改为用路径或 URL 引用它们。

涂掉任何敏感信息，例如 API 密钥、密码或个人身份信息。

如果用户传了参数，就把它们当作对下一个会话重点的描述，并据此调整这份文档。
