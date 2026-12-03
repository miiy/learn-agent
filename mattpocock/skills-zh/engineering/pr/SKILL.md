---
name: pr
description: "撰写 PR 正文时使用。"
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

写 PR 正文时使用这个模板：

```markdown
## 摘要

<图示、diff 草图或树>

## 证据

- **改动前：** <截图/输出/失败的测试运行>
  **改动后：** <截图/输出/通过的测试运行>

## 合并风险

**门：** <单向或双向>

<可选：说明>

**爆炸半径：** <一个词的描述>

<可选：合并后可能的影响>
```

## 各节

跳过所有开场白，文字保持简短。使用 `GLOSSARY.md` 里用户的领域语言。

### 摘要

选能让要点一目了然的最小视图。

- 把逻辑或算法展示为伪代码：

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- 把运行时控制流展示为调用树：

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- 把 UI 结构展示为组件树，包括重要的状态和模块边界：

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- 把文件职责或大范围重构展示为浅层的文件树：

```text
src/
├── commands/       # 解析用户操作
├── sessions/       # 持有会话状态
└── transport/      # 发送 API 请求
```

- 用 Mermaid 展示组件交互、控制流或数据流：

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- 当要点是“变了什么”、且周围的形状已经存在时，用 `diff`。让 diff 的形状与主题相匹配。

组件改动：

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

文件布局改动：

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # 展开斜杠命令
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

调用树或调用栈改动：

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

状态或控制流改动：

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- 当一个代码块大部分是新的、当省略上下文会掩盖归属或顺序、或者当用户需要一份可直接复制的目标形状时，展示整个代码块：

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### 指引

把每个可视化放在它所支撑的那段短文字旁边。只保留回答用户当前问题、或列出解决当前讨论点可选方案所需的调用、文件、props、状态和边界。

你可以只用其中一种，也可以用几种，但不太可能全都用上。凭你的判断行事，别让用户应接不暇。

### 证据

能证明改动可行的具体证据。展示改动前和改动后。

截图是 S 级证据——前提是环境已配置好，且改动是可见的。

基于执行的证据是 A 级。测试结果、控制台输出。用伪代码展示那个之前失败、现在通过的确切测试。

### 合并风险

说明它是单向门还是双向门。双向门你可以走回来，单向门不行。回滚成本低的 PR 风险较低。涉及破坏性操作或难以逆转的决定的改动，属于单向门。

爆炸半径是这个 PR 所引入改动的潜在影响或范围。把所有可能性都考虑进去。例如布局偏移、给使用方造成的破坏、移动端响应式表现等。
