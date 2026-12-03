---
name: using-superpowers
description: 开始任何对话时使用——确立如何查找和使用技能，要求在给出任何回应（包括澄清性提问）之前先调用技能
---

<SUBAGENT-STOP>
如果你是作为子 agent 被派来执行某个具体任务的，忽略本技能。
</SUBAGENT-STOP>

<EXTREMELY-IMPORTANT>
如果你认为某个技能有 1% 的可能适用于你正在做的事，你就**绝对必须**调用该技能。

**如果有技能适用于你的任务，你没有选择的余地。你必须使用它。**

这没有商量的余地。你没法给自己找理由绕过它。
</EXTREMELY-IMPORTANT>

## 规则

**在做任何回应或行动之前，先调用相关或被要求的技能**——包括澄清性提问、探索代码库或检查文件。如果后来发现它不适合当前情况，你可以不用它。

**进入计划模式之前：** 如果你还没有头脑风暴过，先调用 brainstorming 技能。

然后宣布“使用 [技能] 来 [目的]”，并严格按技能执行。如果它有检查清单，每一项创建一个 todo。

## 技能优先级

当多个技能都适用时，流程类技能排在前面——它们确定做法，然后由实现类技能（frontend-design 等）去执行。brainstorming 和 systematic-debugging 是 Superpowers 最常见的流程类技能，但这条规则对任何流程类技能都成立。

- “我们来构建 X 吧” → 先用 superpowers:brainstorming，再用实现类技能。
- “修一下这个 bug” → 先用 superpowers:systematic-debugging，再用领域技能。

## 危险信号

出现这些念头就意味着要停下——你是在给自己找理由：

| 念头 | 实际情况 |
|---------|---------|
| “这只是个简单的问题” | 问题也是任务。查一下有没有技能。 |
| “我得先获得更多上下文” | 检查技能排在澄清性提问**之前**。 |
| “让我先探索一下代码库” | 技能会告诉你**如何**探索。先查。 |
| “我可以快速查一下 git/文件” | 文件里没有对话的上下文。查一下有没有技能。 |
| “让我先收集信息” | 技能会告诉你**如何**收集信息。 |
| “这不需要正式的技能” | 只要技能存在，就用它。 |
| “我记得这个技能” | 技能会演进。读当前的版本。 |
| “这算不上任务” | 行动 = 任务。查一下有没有技能。 |
| “这个技能太小题大做了” | 简单的事会变复杂。用它。 |
| “我就先做这一件事” | **先**查，再做任何事。 |
| “这样感觉很有产出” | 没有纪律的行动浪费时间。技能能防止这一点。 |
| “我知道那是什么意思” | 知道这个概念 ≠ 使用这个技能。调用它。 |

## 平台适配

如果你的 harness 出现在下面，读它的参考文件以了解特殊说明：

- Claude Code：`references/claude-code-tools.md`
- Codex：`references/codex-tools.md`
- Pi：`references/pi-tools.md`
- Antigravity：`references/antigravity-tools.md`
- Hermes Agent：`references/hermes-tools.md`
- Muse：`references/muse-tools.md`

## 用户指令

用户指令（CLAUDE.md、AGENTS.md、GEMINI.md 等，以及直接请求）优先于技能，技能又优先于默认行为。只有当你的人类伙伴明确让你跳过时，才跳过技能流程或指令。
