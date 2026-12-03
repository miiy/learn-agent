---
name: test-driven-development
description: 在实现任何功能或修复 bug 时使用，在写实现代码之前
---

# 测试驱动开发（TDD）

## 概述

先写测试。看着它失败。写最少的代码让它通过。

**核心原则：** 如果你没有看着测试失败，你就不知道它测的是不是对的东西。

**违反规则的字面，就是违反规则的精神。**

## 何时使用

**总是使用：**
- 新功能
- bug 修复
- 重构
- 行为变更

**例外（询问你的人类伙伴）：**
- 一次性原型
- 生成的代码
- 配置文件

在想“就这一次跳过 TDD”？停下。那是自我辩解。

## 铁律

```
没有先写失败的测试，就没有生产代码
```

在测试之前写了代码？删掉它。从头再来。

**没有例外：**
- 不要把它留作“参考”
- 不要在写测试时“改编”它
- 不要看它
- 删除就是删除

从测试出发重新实现。没有商量。

## 红-绿-重构

```dot
digraph tdd_cycle {
    rankdir=LR;
    red [label="RED\n写失败的测试", shape=box, style=filled, fillcolor="#ffcccc"];
    verify_red [label="验证它正确地\n失败", shape=diamond];
    green [label="GREEN\n最少的代码", shape=box, style=filled, fillcolor="#ccffcc"];
    verify_green [label="验证它通过\n全部为绿", shape=diamond];
    refactor [label="REFACTOR\n清理", shape=box, style=filled, fillcolor="#ccccff"];
    next [label="下一步", shape=ellipse];

    red -> verify_red;
    verify_red -> green [label="是"];
    verify_red -> red [label="错误的\n失败"];
    green -> verify_green;
    verify_green -> refactor [label="是"];
    verify_green -> green [label="否"];
    refactor -> verify_green [label="保持\n为绿"];
    verify_green -> next;
    next -> red;
}
```

### RED——写失败的测试

写一个最小的测试，展示应该发生什么。

<Good>
```typescript
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };

  const result = await retryOperation(operation);

  expect(result).toBe('success');
  expect(attempts).toBe(3);
});
```
名字清晰，测试真实行为，只测一件事
</Good>

<Bad>
```typescript
test('retry works', async () => {
  const mock = jest.fn()
    .mockRejectedValueOnce(new Error())
    .mockRejectedValueOnce(new Error())
    .mockResolvedValueOnce('success');
  await retryOperation(mock);
  expect(mock).toHaveBeenCalledTimes(3);
});
```
名字含糊，测的是 mock 而不是代码
</Bad>

**要求：**
- 一个行为
- 清晰的名字
- 真实的代码（除非无法避免，否则不用 mock）

### 验证 RED——看着它失败

**必须做。绝不跳过。**

```bash
npm test path/to/test.test.ts
```

确认：
- 测试失败（而不是报错）
- 失败消息是预期中的
- 失败是因为功能缺失（而不是拼写错误）

**测试通过了？** 你测的是已有的行为。修测试。

**测试报错了？** 修掉错误，重新运行，直到它正确地失败。

### GREEN——最少的代码

写出能让测试通过的最简单的代码。

<Good>
```typescript
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try {
      return await fn();
    } catch (e) {
      if (i === 2) throw e;
    }
  }
  throw new Error('unreachable');
}
```
刚好够通过
</Good>

<Bad>
```typescript
async function retryOperation<T>(
  fn: () => Promise<T>,
  options?: {
    maxRetries?: number;
    backoff?: 'linear' | 'exponential';
    onRetry?: (attempt: number) => void;
  }
): Promise<T> {
  // YAGNI
}
```
过度设计
</Bad>

不要添加功能、重构其他代码，或者在测试之外做“改进”。

### 验证 GREEN——看着它通过

**必须做。**

```bash
npm test path/to/test.test.ts
```

确认：
- 测试通过
- 其他测试仍然通过
- 输出干净（没有错误、警告）

**测试失败了？** 修代码，而不是修测试。

**其他测试失败了？** 现在就修。

**“其他测试”指的是项目的测试套件，而不只是你的文件。**
你写的那条测试跑绿了，不等于整个套件是绿的。在把这次改动称为完成之前，
运行项目的测试命令（光秃秃的 `pytest`、
`npm test`、`cargo test`——仓库用哪个就跑哪个），
哪怕你的任务只点名了一个测试文件。
任务里的范围说明限定的是交付物，而不是你的验证。
那次运行显示出的任何失败——包括不是你造成的——
都要按名字写进你的报告；
一个你眼看着滚过去却没提的红测试，就是一份因遗漏而失真的报告。

### REFACTOR——清理

只在变绿之后：
- 去除重复
- 改进命名
- 提取辅助函数

保持测试为绿。不要添加行为。

### 重复

为下一个功能写下一条失败的测试。

## 好的测试

| 品质 | 好 | 坏 |
|---------|------|-----|
| **最小化** | 只测一件事。名字里有“and”？拆开它。 | `test('validates email and domain and whitespace')` |
| **清晰** | 名字描述行为 | `test('test1')` |
| **体现意图** | 展示期望的 API | 掩盖代码应该做什么 |

写测试或改测试的时候，读 [writing-good-tests.md](writing-good-tests.md)，了解让测试保持诚实的规则：
- 在写测试之前，先说出什么样的生产代码改动会让它失败
- 对真实行为做断言，绝不对 mock 的行为做断言
- 只供测试用的代码放在测试工具里，不放进生产类
- 在 mock 一个依赖之前，先了解它的副作用

## 常见的自我辩解

| 借口 | 实际情况 |
|--------|---------|
| “太简单了，不用测” | 简单的代码也会坏。测试只要 30 秒。 |
| “我以后再测” | 事后写的测试一跑就通过——这什么也证明不了。它们可能测错了东西，测的是实现而不是行为，或者漏掉了你忘记的边界情况。你从没看着它失败，所以也从没证明它能抓到这个 bug。测试先行逼出了那次失败。 |
| “事后写的测试达到同样的目的（重要的是精神而不是仪式）” | 事后的测试回答“这是做什么的？”；先行的测试回答“这应该做什么？”事后写的测试被你已经写好的代码带偏了——你核实的是你记得的情形，而不是你本会发现的情形。有覆盖率，却没有测试有效的证明。 |
| “已经手动测过了” | 手动测试是临时的：没有记录你覆盖了什么，代码变了也没法重跑，压力大时很容易漏掉一些情形。“我试的时候能用”≠ 全面。自动化测试每次都以同样的方式运行。 |
| “删掉等于浪费了 X 个小时” | 沉没成本谬误——那些时间反正已经花掉了。真正的选择是：用 TDD 重写（高置信度），还是留着它、事后再补几个测试（低置信度，很可能有 bug）。留着你不能信任的代码才是浪费。 |
| “留作参考，先写测试” | 你会改编它的。那就是事后测试。删除就是删除。 |
| “得先探索一下” | 可以。把探索的结果扔掉，从 TDD 开始。 |
| “测试难写 = 设计不清晰” | 听测试的。难以测试 = 难以使用。 |
| “TDD 会拖慢我” | TDD **就是**务实的路：在提交之前抓住 bug，防止回归，让你无所畏惧地重构。“务实”的捷径意味着在生产环境里调试——更慢，而不是更快。 |
| “手动测试更快” | 手动测试证明不了边界情况。每次改动你都得重测一遍。 |
| “现有代码没有测试” | 你正在改进它。给现有代码补上测试。 |

## 危险信号——停下，从头再来

- 先写代码后写测试
- 实现之后才写测试
- 测试立刻就通过
- 解释不了测试为什么失败
- 测试“以后”再加
- 给“就这一次”找理由
- “我已经手动测过了”
- “事后写的测试达到同样的目的”
- “重要的是精神而不是仪式”
- “留作参考”或“改编现有代码”
- “已经花了 X 个小时，删掉太浪费”
- “TDD 是教条，我这是在务实”
- “这次情况不一样，因为……”

**这一切都意味着：删掉代码。用 TDD 从头再来。**

## 示例：修复 bug

**bug：** 空邮箱被接受了

**RED**
```typescript
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});
```

**验证 RED**
```bash
$ npm test
FAIL: expected 'Email required', got undefined
```

**GREEN**
```typescript
function submitForm(data: FormData) {
  if (!data.email?.trim()) {
    return { error: 'Email required' };
  }
  // ...
}
```

**验证 GREEN**
```bash
$ npm test
PASS
```

**REFACTOR**
如果有多个字段需要，就提取校验逻辑。

## 验证检查清单

在把工作标记为完成之前：

- [ ] 每个新函数/方法都有测试
- [ ] 实现之前看过每个测试失败
- [ ] 每个测试都是因为预期中的原因失败的（功能缺失，而不是拼写错误）
- [ ] 写的是让每个测试通过的最少代码
- [ ] 所有测试通过
- [ ] 输出干净（没有错误、警告）
- [ ] 测试使用真实的代码（只有无法避免时才用 mock）
- [ ] 边界情况和错误都已覆盖

没法勾上所有的框？你跳过了 TDD。从头再来。

## 卡住的时候

| 问题 | 解决办法 |
|---------|----------|
| 不知道怎么测 | 写出你期望的 API。先写断言。问你的人类伙伴。 |
| 测试太复杂 | 设计太复杂。简化接口。 |
| 什么都得 mock | 代码耦合太紧。使用依赖注入。 |
| 测试的准备工作一大堆 | 提取辅助函数。还是复杂？简化设计。 |

## 与调试的衔接

发现了 bug？写一个复现它的失败测试。遵循 TDD 循环。测试证明修复有效，并防止回归。

绝不在没有测试的情况下修 bug。

## 最终规则

```
生产代码 → 测试已存在，并且先失败过
否则 → 不是 TDD
```

没有你的人类伙伴的许可，就没有例外。
