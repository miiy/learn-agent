# 领域文档

工程技能在探索代码库时应当如何使用本仓库的领域文档。

## 探索之前，先读这些

- 仓库根目录下的 **`GLOSSARY.md`**，或者
- 仓库根目录下的 **`GLOSSARY-MAP.md`**（如果存在）：它为每个上下文指向一份 `GLOSSARY.md`。把与话题相关的每一份都读一读。
- **`docs/adr/`**：读一读涉及你即将工作的区域的 ADR。在多上下文仓库中，也查看 `src/<context>/docs/adr/` 里限定于某个上下文的决定。

如果这些文件中有任何一个不存在，就**静默继续**。不要标记它们的缺失；不要一开始就建议创建它们。`/domain-modeling` 技能（经由 `/grill-with-docs` 和 `/improve-codebase-architecture` 到达）会在术语或决定真正得到解决时按需创建它们。

## 文件结构

单上下文仓库（大多数仓库）：

```
/
├── GLOSSARY.md
├── docs/adr/
│   ├── 0001-event-sourced-orders.md
│   └── 0002-postgres-for-write-model.md
└── src/
```

多上下文仓库（根目录下存在 `GLOSSARY-MAP.md`）：

```
/
├── GLOSSARY-MAP.md
├── docs/adr/                          ← 系统级的决定
└── src/
    ├── ordering/
    │   ├── GLOSSARY.md
    │   └── docs/adr/                  ← 特定于上下文的决定
    └── billing/
        ├── GLOSSARY.md
        └── docs/adr/
```

## 使用术语表的词汇

当你的输出提到一个领域概念时（在 issue 标题里、重构提案里、假设里、测试名称里），使用 `GLOSSARY.md` 中定义的术语。不要漂移到术语表明确回避的同义词上。

如果你需要的概念还不在术语表里，那是一个信号：要么你在发明项目并不使用的说法（重新考虑），要么确实存在一个缺口（把它记下来留给 `/domain-modeling`）。

## 标出与 ADR 的冲突

如果你的输出与一份已有的 ADR 相矛盾，就明确地摆出来，而不是悄悄推翻它：

> *与 ADR-0007（事件溯源的订单）相矛盾，但因为……值得重新翻开*
