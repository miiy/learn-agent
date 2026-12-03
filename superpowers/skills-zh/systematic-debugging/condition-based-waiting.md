# 基于条件的等待

## 概述

不稳定的测试常用武断的延时来猜时序。这会造成竞态条件：测试在快的机器上通过，却在有负载时或在 CI 里失败。

**核心原则：** 等你真正关心的那个条件，而不是猜它需要多久。

## 何时使用

```dot
digraph when_to_use {
    "测试用了 setTimeout/sleep 吗？" [shape=diamond];
    "是在测试时序行为吗？" [shape=diamond];
    "写明为什么需要超时" [shape=box];
    "使用基于条件的等待" [shape=box];

    "测试用了 setTimeout/sleep 吗？" -> "是在测试时序行为吗？" [label="是"];
    "是在测试时序行为吗？" -> "写明为什么需要超时" [label="是"];
    "是在测试时序行为吗？" -> "使用基于条件的等待" [label="否"];
}
```

**在以下情况使用：**
- 测试里有武断的延时（`setTimeout`、`sleep`、`time.sleep()`）
- 测试不稳定（有时通过，有负载时失败）
- 测试在并行运行时超时
- 在等异步操作完成

**以下情况不要使用：**
- 在测试真实的时序行为（防抖、节流间隔）
- 如果使用了武断的超时，一定要写明原因

## 核心模式

```typescript
// ❌ 之前：猜时序
await new Promise(r => setTimeout(r, 50));
const result = getResult();
expect(result).toBeDefined();

// ✅ 之后：等条件
await waitFor(() => getResult() !== undefined);
const result = getResult();
expect(result).toBeDefined();
```

## 常用模式

| 场景 | 模式 |
|----------|---------|
| 等事件 | `waitFor(() => events.find(e => e.type === 'DONE'))` |
| 等状态 | `waitFor(() => machine.state === 'ready')` |
| 等数量 | `waitFor(() => items.length >= 5)` |
| 等文件 | `waitFor(() => fs.existsSync(path))` |
| 复合条件 | `waitFor(() => obj.ready && obj.value > 10)` |

## 实现

通用的轮询函数：
```typescript
async function waitFor<T>(
  condition: () => T | undefined | null | false,
  description: string,
  timeoutMs = 5000
): Promise<T> {
  const startTime = Date.now();

  while (true) {
    const result = condition();
    if (result) return result;

    if (Date.now() - startTime > timeoutMs) {
      throw new Error(`Timeout waiting for ${description} after ${timeoutMs}ms`);
    }

    await new Promise(r => setTimeout(r, 10)); // 每 10ms 轮询一次
  }
}
```

完整的实现见本目录中的 `condition-based-waiting-example.ts`，其中带有来自一次真实调试的领域专用辅助函数（`waitForEvent`、`waitForEventCount`、`waitForEventMatch`）。

## 常见错误

**❌ 轮询太频繁：** `setTimeout(check, 1)`——浪费 CPU
**✅ 修正：** 每 10ms 轮询一次

**❌ 没有超时：** 条件永远不满足时会无限循环
**✅ 修正：** 始终带上超时和清晰的错误

**❌ 过时的数据：** 在循环之前缓存状态
**✅ 修正：** 在循环内部调用 getter 以取得新数据

## 什么时候武断的超时**是对的**

```typescript
// 工具每 100ms 跳一下——需要跳 2 下才能验证部分输出
await waitForEvent(manager, 'TOOL_STARTED'); // 首先：等条件
await new Promise(r => setTimeout(r, 200));   // 然后：等有时序的行为
// 200ms = 以 100ms 为间隔跳 2 下——已写明文档并说明理由
```

**要求：**
1. 先等触发条件
2. 基于已知的时序（而不是猜）
3. 用注释解释原因

## 实际效果

来自一次调试（2025-10-03）：
- 修好了 3 个文件里的 15 个不稳定测试
- 通过率：60% → 100%
- 执行时间：快了 40%
- 不再有竞态条件
