---
name: setup-pre-commit
description: 在当前仓库设置 Husky pre-commit 钩子，配合 lint-staged（Prettier）、类型检查和测试。当用户想添加 pre-commit 钩子、设置 Husky、配置 lint-staged，或添加提交时的格式化/类型检查/测试时使用。
---

# 设置 Pre-Commit 钩子

## 这会设置什么

- **Husky** pre-commit 钩子
- **lint-staged**，对所有暂存文件运行 Prettier
- **Prettier** 配置（如果缺失）
- pre-commit 钩子里的 **typecheck** 和 **test** 脚本

## 步骤

### 1. 探测包管理器

检查是否有 `package-lock.json`（npm）、`pnpm-lock.yaml`（pnpm）、`yarn.lock`（yarn）、`bun.lockb`（bun）。用存在的那一个。不确定时默认用 npm。

### 2. 安装依赖

安装为 devDependencies：

```
husky lint-staged prettier
```

### 3. 初始化 Husky

```bash
npx husky init
```

这会创建 `.husky/` 目录，并把 `prepare: "husky"` 加到 package.json 里。

### 4. 创建 `.husky/pre-commit`

写入这个文件（Husky v9+ 不需要 shebang）：

```
npx lint-staged
npm run typecheck
npm run test
```

**酌情调整**：把 `npm` 换成探测到的包管理器。如果仓库的 package.json 里没有 `typecheck` 或 `test` 脚本，就省略那几行并告诉用户。

### 5. 创建 `.lintstagedrc`

```json
{
  "*": "prettier --ignore-unknown --write"
}
```

### 6. 创建 `.prettierrc`（如果缺失）

只在没有 Prettier 配置时才创建。使用这些默认值：

```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

### 7. 验证

- [ ] `.husky/pre-commit` 已存在且可执行
- [ ] `.lintstagedrc` 已存在
- [ ] package.json 中的 `prepare` 脚本是 `"husky"`
- [ ] `prettier` 配置已存在
- [ ] 运行 `npx lint-staged` 确认它能工作

### 8. 提交

暂存所有改动过/新建的文件，并用以下信息提交：`Add pre-commit hooks (husky + lint-staged + prettier)`

这会走一遍新的 pre-commit 钩子：是一次很好的冒烟测试，能确认一切正常。

## 备注

- Husky v9+ 不需要钩子文件里有 shebang
- `prettier --ignore-unknown` 会跳过 Prettier 无法解析的文件（图片等）
- pre-commit 先运行 lint-staged（快速，只针对暂存文件），然后运行完整的类型检查和测试
