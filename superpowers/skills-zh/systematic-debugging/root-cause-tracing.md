# 根本原因追踪

## 概述

bug 常常在调用栈深处显形（git init 在错误的目录里执行、文件创建在了错误的位置、数据库以错误的路径打开）。你的本能是在错误出现的地方修，但那是在治症状。

**核心原则：** 沿调用链回溯，直到找到最初的触发点，然后在源头修。

## 何时使用

```dot
digraph when_to_use {
    "bug 在栈深处出现吗？" [shape=diamond];
    "能往回追踪吗？" [shape=diamond];
    "在症状处修" [shape=box];
    "追踪到最初的触发点" [shape=box];
    "更好：再加上纵深防御" [shape=box];

    "bug 在栈深处出现吗？" -> "能往回追踪吗？" [label="是"];
    "能往回追踪吗？" -> "追踪到最初的触发点" [label="是"];
    "能往回追踪吗？" -> "在症状处修" [label="否——死路"];
    "追踪到最初的触发点" -> "更好：再加上纵深防御";
}
```

**在以下情况使用：**
- 错误发生在执行深处（而不是在入口点）
- 堆栈跟踪显示很长的调用链
- 不清楚无效数据是从哪里来的
- 需要找出是哪段测试/代码触发了这个问题

## 追踪过程

### 1. 观察症状
```
Error: git init failed in ~/project/packages/core
```

### 2. 找到直接原因
**是什么代码直接导致了这个？**
```typescript
await execFileAsync('git', ['init'], { cwd: projectDir });
```

### 3. 问：是谁调用了它？
```typescript
WorktreeManager.createSessionWorktree(projectDir, sessionId)
  → called by Session.initializeWorkspace()
  → called by Session.create()
  → called by test at Project.create()
```

### 4. 继续向上追踪
**传进来的是什么值？**
- `projectDir = ''`（空字符串！）
- 空字符串作为 `cwd` 会解析成 `process.cwd()`
- 那就是源码目录！

### 5. 找到最初的触发点
**空字符串是从哪里来的？**
```typescript
const context = setupCoreTest(); // 返回 { tempDir: '' }
Project.create('name', context.tempDir); // 在 beforeEach 之前就被访问了！
```

## 加上堆栈跟踪

没法手工追踪时，加上插桩：

```typescript
// 在有问题的操作之前
async function gitInit(directory: string) {
  const stack = new Error().stack;
  console.error('DEBUG git init:', {
    directory,
    cwd: process.cwd(),
    nodeEnv: process.env.NODE_ENV,
    stack,
  });

  await execFileAsync('git', ['init'], { cwd: directory });
}
```

**关键：** 在测试里用 `console.error()`（不要用 logger——它可能不显示）

**运行并捕获：**
```bash
npm test 2>&1 | grep 'DEBUG git init'
```

**分析堆栈跟踪：**
- 找测试文件的名字
- 找到触发这次调用的行号
- 识别模式（同一个测试？同一个参数？）

## 找出是哪个测试造成了污染

如果某个东西在测试期间出现，但你不知道是哪个测试：

使用本目录中的二分脚本 `find-polluter.sh`：

```bash
bash ./find-polluter.sh '.git' 'src/**/*.test.ts'
```

它逐个运行测试，在第一个污染者处停下。用法见脚本。

## 真实示例：空的 projectDir

**症状：** `.git` 被创建在了 `packages/core/` 里（源码目录）

**追踪链：**
1. `git init` 在 `process.cwd()` 中运行 ← cwd 参数为空
2. WorktreeManager 被调用时 projectDir 为空
3. Session.create() 传入了空字符串
4. 测试在 beforeEach 之前访问了 `context.tempDir`
5. setupCoreTest() 最初返回 `{ tempDir: '' }`

**根本原因：** 顶层变量初始化时访问了空值

**修复：** 把 tempDir 改成一个 getter，如果在 beforeEach 之前被访问就抛错

**同时加上了纵深防御：**
- 第 1 层：Project.create() 校验目录
- 第 2 层：WorkspaceManager 校验它非空
- 第 3 层：NODE_ENV 守卫拒绝在 tmpdir 之外执行 git init
- 第 4 层：在 git init 之前记录堆栈跟踪

## 关键原则

```dot
digraph principle {
    "找到了直接原因" [shape=ellipse];
    "能再往上追一层吗？" [shape=diamond];
    "往回追踪" [shape=box];
    "这里是源头吗？" [shape=diamond];
    "在源头修" [shape=box];
    "在每一层加校验" [shape=box];
    "bug 不可能发生" [shape=doublecircle];
    "绝不只修症状" [shape=octagon, style=filled, fillcolor=red, fontcolor=white];

    "找到了直接原因" -> "能再往上追一层吗？";
    "能再往上追一层吗？" -> "往回追踪" [label="是"];
    "能再往上追一层吗？" -> "绝不只修症状" [label="否"];
    "往回追踪" -> "这里是源头吗？";
    "这里是源头吗？" -> "往回追踪" [label="否——继续往上"];
    "这里是源头吗？" -> "在源头修" [label="是"];
    "在源头修" -> "在每一层加校验";
    "在每一层加校验" -> "bug 不可能发生";
}
```

**绝不在错误出现的地方就地修。** 回溯找到最初的触发点。

## 堆栈跟踪提示

**在测试里：** 用 `console.error()`，不要用 logger——logger 可能被抑制
**在操作之前：** 在危险操作之前记录，而不是在它失败之后
**带上上下文：** 目录、cwd、环境变量、时间戳
**捕获堆栈：** `new Error().stack` 显示完整的调用链

## 实际效果

来自一次调试（2025-10-03）：
- 通过 5 层追踪找到根本原因
- 在源头修复（getter 校验）
- 加上了 4 层防御
- 1847 个测试通过，零污染
