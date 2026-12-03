---
name: setup-ts-deep-modules
description: 把 dependency-cruiser 接入一个 TypeScript 仓库，让每个包都成为深模块：实现藏在子文件夹里，只能通过其入口文件访问。用户调用。
disable-model-invocation: true
---

# 设置 TS 深模块

让本仓库中的每个包都成为一个**深模块**：大量行为藏在一个小接口背后。一个包的公共表面就是它的**入口点**（位于包根目录的文件），它子文件夹里的一切都是隐藏的。本技能会安装 [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) 以及让入口点成为唯一进门的规则，然后证明这些规则真的会咬人。

关于词汇（深模块、接口、接缝、深度），用 Skill 工具调用 “codebase-design”，并全程使用它的语言。

## 它所强制的形状

```
src/packages/
  <name>/
    index.ts        ← 一个入口点（公共）。从外部导入它。
    client.ts       ← 另一个入口点。包可以暴露多个。
    lib/            ← 实现：对外部隐藏，内部可以自由互相导入。
    tests/          ← 就近放置的测试 + fixture（一个子文件夹，所以是私有的）。
```

公共表面是这个包的**根文件**，而不是某个被指定的 `index.ts`。按照约定，实现放在 `lib/` 里，测试放在 `tests/` 里，这让每个包都有同样的双文件夹形状。不过规则本身是通用的：*任何*子文件夹里的*任何*东西都是私有的，所以你永远不需要为了新增一个文件夹而扩展配置。

四条规则，全部为 `error`：

1. **入口点边界**：包外部的代码（应用代码或另一个包）只能导入该包的入口点（它的根文件），绝不能导入它子文件夹里的任何东西。
2. **包内自由**：一个包自己的文件可以自由地互相导入。
3. **测试经由入口点**：`<pkg>/tests/` 下的文件可以导入任何包的入口点以及它们自己的 `tests/` fixture，但绝不能导入任何包的子文件夹内部（哪怕是它们自己的）。跨包的集成测试没有问题；深层导入不行。
4. **无环**：不允许依赖环。

**要入口点，不要桶文件。** 因为公共表面是*每一个*根文件，一个包可以暴露几个小的入口点（`index.ts`、`client.ts`、`server.ts`），而不是把所有东西都从一个大得吓人的 `index.ts` 里过一遍。不鼓励使用把整棵子树重新导出的桶文件；让入口点保持小，并把实现藏在子文件夹里。

分层（哪些包可以依赖哪些包）是一个*不同的*关注点，它在配置里留作一段带注释的桩，由这个仓库自己来填。

## 步骤

### 1. 探测环境

- **包管理器**：`pnpm-lock.yaml` → pnpm，`yarn.lock` → yarn，`bun.lockb` → bun，否则是 npm。下面每条命令都用它（`pnpm`/`yarn`/`npm run`/`bunx`）。
- **包根目录**：如果存在 `src/`，就用 `src/packages`，否则用 `packages`。如果仓库已经有另一种明显的约定，就与用户确认这个选择。
- **已有配置**：检查是否有 `.dependency-cruiser.*` 文件。如果已存在，**不要**覆盖它：把这四条规则和这些选项合并进去，并告诉用户你添加了什么。

**完成标准：** 包管理器、包根目录和已有配置的状态都已查明。

### 2. 安装 dependency-cruiser

用探测到的包管理器把 `dependency-cruiser` 安装为 devDependency。

**完成标准：** `dependency-cruiser` 已在 `devDependencies` 中。

### 3. 写入配置

把 [`dependency-cruiser.config.cjs`](./dependency-cruiser.config.cjs) 复制到仓库根目录，命名为 `.dependency-cruiser.cjs`。把 `PACKAGES_ROOT` 设为第 1 步探测到的根目录。这些规则基于路径深度、与扩展名无关，所以其他什么都不需要调整。

**完成标准：** `.dependency-cruiser.cjs` 已存在且 `PACKAGES_ROOT` 正确，并且四条 forbidden 规则都在。

### 4. 把它接进检查

- 添加一个 `lint:boundaries` 脚本：`depcruise <packages-root>`（或 `depcruise src`）。
- 把它并入仓库的总检查命令，也就是已经运行类型检查的那一条（例如 `check` / `ci` / `validate` 脚本）。**不要**动 `tsconfig`，也不要添加路径别名。
- 如果没有总检查脚本，就添加 `lint:boundaries`，并告诉用户把它纳入 CI。

**完成标准：** `lint:boundaries` 已存在，并且与类型检查作为同一条命令的一部分运行。

### 5. 搭建示例包

创建一个纳入版本控制的 `<packages-root>/example/`，作为“照我抄”模板：

- `index.ts` 是一个入口点。导出一个委托给内部文件的函数（这样这个包看上去就是*深的*，而不是透传）。
- `lib/impl.ts`：一个位于**子文件夹**里的内部文件，由 `index.ts` 导入，从外部不可达。
- `tests/example.test.ts` **只**导入 `../index`（一个入口点），并针对公共函数做断言。

告诉用户这是一个起步模板，可以复制，也可以删除。

**完成标准：** 示例包已存在，通过一个根入口点暴露其行为，并把 `impl` 藏在一个子文件夹里。

### 6. 证明规则会咬人

这是整个技能的完成标准：一份遇到违规也不失败的配置一文不值。

1. 运行 `lint:boundaries`。它在干净的示例上必须**通过**。
2. 在 `tests/example.test.ts` 中临时加一个深层导入（例如 `import { thing } from "../lib/impl"`）。再次运行 `lint:boundaries`；它必须以 `tests-through-entrypoints` **失败**。
3. 撤销这个深层导入。再运行一次，它必须**通过**。

**完成标准：** 你已经观察到一次通过，然后在深层导入上失败，然后再次通过。如果第 2 步没有失败，说明规则没有接对，所以要先修好再收尾。

### 7. 把约定写成文档

在**包文件夹里**（`<packages-root>/README.md`，与它所管辖的各个包放在一起）写一份 `README.md`，内容包括：`src/packages/<name>/` 的布局（入口点在根目录，`lib/` 放实现，`tests/` 放测试），“只通过包的入口点（它的根文件）导入”，以及如何运行 `lint:boundaries`。明确地**不鼓励桶文件**：暴露几个小的入口点，而不是通过一个 index 重新导出一整棵子树。内容只保留那段“照我抄”的代码片段，加上四条规则各一段话。

然后从仓库的 agent 指令文件（有 `CLAUDE.md` 则用它，否则用 `AGENTS.md`；两者都没有就创建 `AGENTS.md`）添加一个指向它的**上下文指针**。一行就够了，例如 `Packages are deep modules: see [src/packages/README.md](./src/packages/README.md) before adding or importing one.` 正是这一点让 agent 能够发现这条边界规则，而不是被它绊倒。

**完成标准：** `<packages-root>/README.md` 已存在并且不鼓励桶文件，并且仓库的 `CLAUDE.md`/`AGENTS.md` 链接到它。

## 备注

- 配置里的 `$1` 反向引用（dependency-cruiser 的分组匹配）正是让一个包能够访问自己的内部、而外人不能的东西。不要把它们展平成每个包各自独立的规则。
- 公共还是私有由**深度**决定：一个包的根文件是入口点；子文件夹里的任何东西都是私有的。约定俗成的子文件夹是 `lib/`（实现）和 `tests/`，但规则并没有把它们写死：任何子文件夹都是私有的，所以新增一个文件夹永远不需要改配置。添加一个入口点只是添加一个根文件（不用桶文件）。
- 各个包是**扁平的**：根目录下只有直接子目录这一层。一个包的内部想嵌套多深都可以；一个包不能包含另一个包。
- 使用 `.cjs`（而不是 `.js`），这样配置里的 `module.exports` 即使在 `"type": "module"` 的仓库里也能工作。
