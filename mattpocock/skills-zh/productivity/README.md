# 效率

通用的工作流工具，不限于代码。

## 用户调用

只有当你亲自输入时才能触达（Claude Code：`disable-model-invocation: true`；Codex：`agents/openai.yaml` 里的 `policy.allow_implicit_invocation: false`）。

- **[grill-me](./grill-me/SKILL.md)**：就一个方案或设计接受毫不留情的拷问，直到设计树的每一个分支都得到解决。
- **[handoff](./handoff/SKILL.md)**：把当前对话压缩成一份交接文档，好让另一个 agent 接着干。
- **[teach](./teach/SKILL.md)**：跨多次会话教用户一项新技能或新概念，并把当前目录用作有状态的教学工作区。
- **[to-questionnaire](./to-questionnaire/SKILL.md)**：把一个你无法独自回答的决定，变成一份 Markdown 问卷，交给能回答的那个人（可以异步填写，也可以在会议上一起填）。
- **[wait-what](./wait-what/SKILL.md)**：只要有一条消息没看懂，立刻触发它。agent 会补上你缺失的上下文，用大白话、使用你 `GLOSSARY.md` 里的词汇，把那条消息重新讲一遍。

## 模型调用

模型或用户都可以触达（用丰富的触发措辞，让模型能够主动选用它们）。

- **[grilling](./grilling/SKILL.md)**：就一个方案、决定或想法毫不留情地访谈用户，直到设计树的每一个分支都得到解决。
- **[writing-for-agents](./writing-for-agents/SKILL.md)**：为 agent 撰写文档：技能、AGENTS.md/CLAUDE.md，以及任何 agent 会经由指针触及的文档。
