# 进行中

Beta 版。这些技能是有意公开的：试试看，然后告诉我哪里坏了。在它们毕业进入稳定分类之前，它们既不包含在插件里，也不包含在顶层 README 中；它们没有文档页面，而且可能毫无预兆地变动或消失。

插件不会提供这些技能。请直接安装某一个：

```bash
npx skills@latest add mattpocock/skills --skill=<name>
```

- **[loop-me](./loop-me/SKILL.md)**：跨多次会话把自己拷问出可实现的工作流规格，并把当前目录用作有状态的工作区。用户调用。
- **[writing-beats](./writing-beats/SKILL.md)**：把一篇文章塑形为一段由节拍组成的旅程，《选择你自己的冒险》那种风格。选一个起始节拍，只写这个节拍，然后转到下一个，直到文章自然收尾。
- **[writing-fragments](./writing-fragments/SKILL.md)**：一场拷问，从你身上挖掘碎片（各式各样的写作小料），并把它们追加到同一份文档里，作为未来文章的素材。
- **[writing-shape](./writing-shape/SKILL.md)**：拿一份装着素材的 markdown 文件，一段一段把它塑形成文章，每一步都论证排版上的选择。
- **[claude-handoff](./claude-handoff/SKILL.md)**：把当前对话交接给一个全新的后台 agent，由它立刻接手工作；通过 `claude --bg` 以一份交接摘要作为它的初始输入。用户调用。
- **[setup-ts-deep-modules](./setup-ts-deep-modules/SKILL.md)**：把 dependency-cruiser 接入一个 TypeScript 仓库，让每个包都成为深模块：实现藏在子文件夹里，只能通过其入口文件访问，测试也经由这些入口来驱动它。用户调用。
- **[software-factory](./software-factory/SKILL.md)**：设计软件工厂时使用的共享语言：它运行哪些任务，接入哪些服务。在拷问环节中一并调用。用户调用。
- **[chief-of-staff](./chief-of-staff/SKILL.md)**：把工作委派给全新的子 agent，并把这件事教会你的东西记进一份带日期的 wiki，好让下一次会话接着往下走。用户调用。
- **[perfect-docs](./perfect-docs/SKILL.md)**：一个库的文档站的目标状态：快速开始、Learn、Guides 和 Reference，每个事实只有一个归宿，概念按学习图顺序排列，每个代码示例都对照源码核验过，每个导出都有覆盖，严格的交叉链接和重定向。
