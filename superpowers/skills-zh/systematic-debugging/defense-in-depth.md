# 纵深防御校验

## 概述

当你修复一个由无效数据引起的 bug 时，在一处加上校验似乎就够了。但那一道单独的检查可以被不同的代码路径、重构或 mock 绕过。

**核心原则：** 在数据经过的**每一层**都做校验。让这个 bug 在结构上不可能发生。

## 为什么要多层

单层校验：“我们修好了这个 bug”
多层校验：“我们让这个 bug 不可能发生”

不同的层抓住不同的情况：
- 入口校验抓住大多数 bug
- 业务逻辑抓住边界情况
- 环境守卫防止特定上下文中的危险
- 调试日志在其他层失守时派上用场

## 四个层

### 第 1 层：入口点校验
**目的：** 在 API 边界上拒绝明显无效的输入

```typescript
function createProject(name: string, workingDirectory: string) {
  if (!workingDirectory || workingDirectory.trim() === '') {
    throw new Error('workingDirectory cannot be empty');
  }
  if (!existsSync(workingDirectory)) {
    throw new Error(`workingDirectory does not exist: ${workingDirectory}`);
  }
  if (!statSync(workingDirectory).isDirectory()) {
    throw new Error(`workingDirectory is not a directory: ${workingDirectory}`);
  }
  // ……继续
}
```

### 第 2 层：业务逻辑校验
**目的：** 确保数据对这个操作来说是合理的

```typescript
function initializeWorkspace(projectDir: string, sessionId: string) {
  if (!projectDir) {
    throw new Error('projectDir required for workspace initialization');
  }
  // ……继续
}
```

### 第 3 层：环境守卫
**目的：** 在特定上下文中阻止危险操作

```typescript
async function gitInit(directory: string) {
  // 在测试中，拒绝在临时目录之外执行 git init
  if (process.env.NODE_ENV === 'test') {
    const normalized = normalize(resolve(directory));
    const tmpDir = normalize(resolve(tmpdir()));

    if (!normalized.startsWith(tmpDir)) {
      throw new Error(
        `Refusing git init outside temp dir during tests: ${directory}`
      );
    }
  }
  // ……继续
}
```

### 第 4 层：调试插桩
**目的：** 捕获上下文以供事后分析

```typescript
async function gitInit(directory: string) {
  const stack = new Error().stack;
  logger.debug('About to git init', {
    directory,
    cwd: process.cwd(),
    stack,
  });
  // ……继续
}
```

## 应用这个模式

发现 bug 时：

1. **追踪数据流**——坏值从哪里产生？在哪里被使用？
2. **标出所有检查点**——列出数据经过的每一个点
3. **在每一层加校验**——入口、业务、环境、调试
4. **测试每一层**——试着绕过第 1 层，验证第 2 层能抓住它

## 来自一次会话的示例

bug：空的 `projectDir` 导致 `git init` 在源码目录里执行

**数据流：**
1. 测试准备 → 空字符串
2. `Project.create(name, '')`
3. `WorkspaceManager.createWorkspace('')`
4. `git init` 在 `process.cwd()` 中运行

**加上的四个层：**
- 第 1 层：`Project.create()` 校验非空/存在/可写
- 第 2 层：`WorkspaceManager` 校验 projectDir 非空
- 第 3 层：`WorktreeManager` 在测试中拒绝在 tmpdir 之外执行 git init
- 第 4 层：在 git init 之前记录堆栈跟踪

**结果：** 1847 个测试全部通过，bug 不可能复现

## 关键洞见

四个层都是必要的。在测试期间，每一层都抓住了其他层漏掉的 bug：
- 不同的代码路径绕过了入口校验
- mock 绕过了业务逻辑检查
- 不同平台上的边界情况需要环境守卫
- 调试日志识别出了结构性的误用

**不要止步于一个校验点。** 在每一层都加上检查。
