# 最终评审与收尾

属于 superpowers:subagent-driven-development 的一部分。计划中的每个任务
都已完成。

最终的整分支评审也有一份评审包：按绝对路径运行
`bash scripts/review-package PLAN_FILE MERGE_BASE HEAD`，
就在你正在执行的工作树里运行（MERGE_BASE = 分支起点的那次提交，
例如 `git merge-base main HEAD`），并把打印出来的路径
放进最终评审的派发内容里，这样最终评审者只读一个文件，
而不是用 git 命令重新推导分支的 diff。
用现有的最强模型派发（见 SKILL.md 的“模型选择”），
使用 superpowers:requesting-code-review 的
[code-reviewer.md](../../requesting-code-review/code-reviewer.md)。
把它指向台账中推迟的 minor 行和搁置行，
好让它能分诊出哪些必须在合并之前修复。

如果最终的整分支评审返回了发现，派发**一个**修复子 agent，
带上完整的发现清单——而不是每条发现派一个修复者。
按条派发的修复者每一个都要重建上下文、重新运行测试套件；
一个真实会话的最终评审修复潮，花得比它所有任务加起来还多。
然后对这波修复恰好运行一次限定范围的复审
（按绝对路径运行 `bash scripts/review-package PLAN_FILE FIX_BASE HEAD`，
就在你正在执行的工作树里，针对修复范围，
[re-review-prompt.md](../re-review-prompt.md)）。
对任何残留的发现，按修复循环的熔断器
（references/fix-loop.md）来裁决：带着裁定搁置，
或者对承重的那些做出裁定，并把你决定的记入台账。
只有那四件会让运行中的计划停下的东西（SKILL.md 开头）
才会在这里让你停下。没有第二波修复——
残留的承重发现，会在 finishing-a-development-branch 呈现各选项时浮到你的人类伙伴面前。

### 收尾

在删除任何东西之前，把台账里每一行含有 `Ruling:` 的内容——
预检裁定、搁置的发现、熔断裁决，全都在内——
汇总到你的最终消息里，放在“Rulings I made”之下，
按你做出它们的顺序排列，每条都带上如果错了的代价。这份清单是详尽的：
台账里有一条裁定，清单里就有它。这份清单是唯一的地方，
你替你的人类伙伴做出的决定经由它抵达他们——他们读它，
并返工你做错的任何东西。一条随工作区一起消亡的裁定，
等于偷偷做了一个决定。

当最终的整分支评审干净、它的修复也已合并时，
删除这份计划的工作区（`rm -rf <workspace>`）——
现在 git 历史就是记录了。同级目录属于其他计划；
不要动它们。

使用 superpowers:finishing-a-development-branch。
