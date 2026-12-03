# GLOSSARY.md 格式

## 结构

```md
# {上下文名称}

{用一两句话描述这个上下文是什么、为什么存在。}

## 语言

**Order**：
{对这个术语的一两句描述}
_避免使用_：Purchase、transaction

**Invoice**：
在交付之后发给 **Order** 的 **Customer** 的付款请求。
_避免使用_：Bill、payment request

**Customer**：
下 **Order** 的个人或组织。
_避免使用_：Client、buyer、account
```

## 规则

- **要有主见。** 当同一个概念存在多个说法时，挑出最好的那个，并把其余的列在 `_Avoid_` 下面。
- **定义要紧凑。** 最多一两句话。定义它**是**什么，而不是它做什么。
- **在定义里把其他术语表的术语加粗。** 当某条定义提到另一个术语时，把它写成 `**Order**`，并让周围的句子说明两者如何关联。
- **只收录特定于本项目上下文的术语。** 通用编程概念（超时、错误类型、工具函数模式）不属于这里，哪怕项目大量使用它们。添加一个术语之前先问：这是本上下文独有的概念，还是通用编程概念？只有前者属于这里。
- **当自然的分组出现时，把术语归到各个小标题之下。** 如果所有术语都属于同一个内聚的领域，平铺的列表也可以。

## 单上下文与多上下文仓库

**单上下文（大多数仓库）：** 仓库根目录下有一个 `GLOSSARY.md`。

**多上下文：** 仓库根目录下的一份 `GLOSSARY-MAP.md` 列出各个上下文、它们在哪里，以及它们彼此如何关联：

```md
# 术语表地图

## 上下文

- [Ordering](./src/ordering/GLOSSARY.md)：接收并跟踪客户订单
- [Billing](./src/billing/GLOSSARY.md)：生成发票并处理付款
- [Fulfillment](./src/fulfillment/GLOSSARY.md)：管理仓库拣货与发货

## 关系

- **Ordering → Fulfillment**：Ordering 发出 `OrderPlaced` 事件；Fulfillment 消费这些事件以开始拣货
- **Fulfillment → Billing**：Fulfillment 发出 `ShipmentDispatched` 事件；Billing 消费这些事件以生成发票
- **Ordering ↔ Billing**：共享 `CustomerId` 和 `Money` 的类型
```

本技能会推断适用哪种结构：

- 如果存在 `GLOSSARY-MAP.md`，就读它来找到各个上下文
- 如果只存在根目录的 `GLOSSARY.md`，就是单上下文
- 如果两者都不存在，就在第一个术语得到厘清时按需创建一个根目录的 `GLOSSARY.md`

当存在多个上下文时，推断当前话题与哪一个相关。如果不清楚，就问。
