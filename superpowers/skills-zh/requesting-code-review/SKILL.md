---
name: requesting-code-review
description: 在完成任务、实现主要功能或合并之前使用，以核实工作满足需求
---

# 请求代码评审

派发一个代码评审者子 agent，在问题级联扩大之前抓住它们。评审者拿到的是为评估而精心构建的上下文——绝不是你会话的历史。

**核心原则：** 尽早评审，经常评审。

## 何时请求评审

**必须：**
- 在子 agent 驱动开发中每个任务之后
- 完成主要功能之后
- 合并到 main 之前

**可选但有价值：**
- 卡住的时候（换个新视角）
- 重构之前（检查基线）
- 修复复杂 bug 之后

## 如何请求

**1. 获取 git SHA：**
```bash
BASE_SHA=$(git rev-parse HEAD~1)  # 或者：git merge-base origin/main HEAD
HEAD_SHA=$(git rev-parse HEAD)
```

**2. 派发代码评审者子 agent：**

派发一个 `general-purpose` 子 agent，按 [code-reviewer.md](code-reviewer.md) 中的模板填写

**占位符：**
- `{DESCRIPTION}`——你构建了什么的简要摘要
- `{PLAN_OR_REQUIREMENTS}`——它应该做什么
- `{BASE_SHA}`——起点提交
- `{HEAD_SHA}`——终点提交

**3. 根据反馈行动：**
- 立刻修复 Critical 问题
- 在继续之前修复 Important 问题
- 把 Minor 问题记下来，留待以后
- 评审者错了就反驳（附上理由）

## 示例

```
[刚完成任务 2：添加校验函数]

你：继续之前，我先请求一次代码评审。

BASE_SHA=$(git log --oneline | grep "Task 1" | head -1 | cut -d' ' -f1)
HEAD_SHA=$(git rev-parse HEAD)

[派发代码评审者子 agent]
  DESCRIPTION: 添加了 verifyIndex() 和 repairIndex()，带 4 种问题类型
  PLAN_OR_REQUIREMENTS: 来自 docs/superpowers/plans/deployment-plan.md 的任务 2
  BASE_SHA: a7981ec
  HEAD_SHA: 3df7661

[子 agent 返回]：
  Strengths: 架构干净，测试是真实的
  Issues:
    Important: 缺少进度指示
    Minor: 汇报间隔用了魔法数字（100）
  Assessment: 可以继续

你：[修复进度指示]
[继续任务 3]
```

## 常见的自我辩解

| 借口 | 实际情况 |
|--------|---------|
| “我自己看一遍 diff 就行了，不派评审者了” | 你是协调者——在内联看 diff 会烧掉你继续推动工作所需要的上下文窗口。派发一个评审者子 agent：diff 和评估都留在它的上下文里，回到你这里的只有发现。 |
| “评审者需要我的整个会话历史才能理解这次改动” | 把精心构建的上下文交给它，绝不要给会话的历史。这样评审者关注的是工作成果，而不是你的思考过程。 |

## 危险信号

**绝不：**
- 因为“很简单”就跳过评审
- 无视 Critical 问题
- 带着没修的 Important 问题继续
- 对正确的技术反馈进行争辩

**如果评审者错了：**
- 用技术理由反驳
- 给出能证明它可行的代码/测试
- 请求澄清

模板见：[code-reviewer.md](code-reviewer.md)
