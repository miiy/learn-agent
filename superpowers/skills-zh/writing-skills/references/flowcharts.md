# 技能中的流程图

属于 superpowers:writing-skills 的一部分。

## 流程图的使用

```dot
digraph when_flowchart {
    "需要展示信息吗？" [shape=diamond];
    "是一个我可能做错的决定吗？" [shape=diamond];
    "用 markdown" [shape=box];
    "小的行内流程图" [shape=box];

    "需要展示信息吗？" -> "是一个我可能做错的决定吗？" [label="是"];
    "是一个我可能做错的决定吗？" -> "小的行内流程图" [label="是"];
    "是一个我可能做错的决定吗？" -> "用 markdown" [label="否"];
}
```

**只在以下情况使用流程图：**
- 不显而易见的决策点
- 你可能过早停下的流程循环
- “什么时候用 A、什么时候用 B”的决定

**绝不要把流程图用于：**
- 参考材料 → 表格、列表
- 代码示例 → Markdown 代码块
- 线性的指令 → 编号列表
- 没有语义的标签（step1、helper2）

graphviz 的风格规则，见本目录中的 `graphviz-conventions.dot`。

**可视化给你的人类伙伴看：** 用 writing-skills 目录中的 `render-graphs.js` 把某个技能的流程图渲染成 SVG，在那个目录下运行：
```bash
node ./render-graphs.js ../some-skill           # 每张图单独输出
node ./render-graphs.js ../some-skill --combine # 所有图合成一张 SVG
```
