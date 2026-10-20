---
name: "speckit-implement"
description: "通过处理并执行 tasks.md 中定义的所有任务来落实实现计划"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/implement.md"
---


## 用户输入

```text
$ARGUMENTS
```

在继续之前，你**必须**考虑用户输入（如果不为空）。

## 执行前检查

**检查扩展钩子（在实现之前）**：
- 检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取它并查找 `hooks.before_implement` 键下的条目
- 如果 YAML 无法解析或无效，不要静默跳过：告知用户 `.specify/extensions.yml` 无法读取（附上解析器错误），并且未检查任何钩子，包括其中注册的任何强制（`optional: false`）钩子，然后正常继续
- 过滤掉 `enabled` 显式为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为启用。
- 对于每个剩余钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或者该字段为 null/空，则将该钩子视为可执行
  - 如果钩子定义了非空 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现
- 从钩子命令名构造命令调用时，将点（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对每个可执行钩子，根据其 `optional` 标志输出以下内容：
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选前置钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示：{prompt}
    执行方式：`/{command}`
    ```
  - **强制钩子**（`optional: false`）：
    ```
    ## 扩展钩子

    **自动前置钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}

    在进入执行大纲之前，等待钩子命令的结果。
    ```
    在输出上面的代码块之后，你**必须**真正调用该钩子并等待其结束，然后才能继续。以你在本 agent/会话中运行该命令的相同方式运行它（实际调用可能不同于上面展示的字面 `{command}` id，例如 skills 模式下的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 运行它）。仅输出该代码块并不会真正运行钩子。
- 如果没有注册任何钩子，或 `.specify/extensions.yml` 不存在，静默跳过

## 执行大纲

1. 从仓库根目录运行 `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks`，并解析 FEATURE_DIR 和 AVAILABLE_DOCS 列表。所有路径都必须是绝对路径。对于参数中的单引号，例如 "I'm Groot"，使用转义语法：例如 'I'\''m Groot'（或者尽可能使用双引号："I'm Groot"）。

2. **检查检查清单状态**（如果 FEATURE_DIR/checklists/ 存在）：
   - 将检查清单标记视为只读评审关卡：扫描复选框状态、报告状态，并在需要时先询问再继续；不要修改检查清单文件或标记
   - `checklists/requirements.md` 是由 `$speckit-specify` 和 `$speckit-clarify` 维护的内置规格质量检查清单；由 `$speckit-checklist` 生成的自定义检查清单是评审者拥有的需求质量评审产物
   - 对于自定义检查清单，`[x]` 表示评审者已判定需求质量准则得到满足；它**不**表示实现工作已经完成
   - 扫描 checklists/ 目录下的所有检查清单文件
   - 对每个检查清单，统计：
     - 总条目数：所有匹配 `- [ ]` 或 `- [X]` 或 `- [x]` 的行
     - 已勾选条目数：匹配 `- [X]` 或 `- [x]` 的行
     - 未勾选条目数：匹配 `- [ ]` 的行
   - 创建状态表：

     ```text
     | 检查清单 | 总数 | 已勾选 | 未勾选 | 状态 |
     |-----------|-------|---------|-----------|--------|
     | ux.md     | 12    | 12      | 0         | ✓ PASS |
     | test.md   | 8     | 5       | 3         | ✗ FAIL |
     | security.md | 6   | 6       | 0         | ✓ PASS |
     ```

   - 计算总体状态：
     - **PASS**：所有检查清单的未勾选条目数均为 0
     - **FAIL**：一个或多个检查清单存在未勾选条目

   - **如果任何检查清单存在未勾选条目**：
     - 显示包含未勾选条目数量的表格
     - **停止**并询问："部分检查清单存在未勾选条目。你仍然要继续实现吗？（yes/no）"
     - 等待用户响应后再继续
     - 如果用户回答 "no" 或 "wait" 或 "stop"，停止执行
     - 如果用户回答 "yes" 或 "proceed" 或 "continue"，进入第 3 步

   - **如果所有检查清单都已勾选**：
     - 显示表格，表明所有检查清单均已通过
     - 自动进入第 3 步

3. 加载并分析实现上下文：
   - **必需**：读取 tasks.md，获取完整任务清单和执行计划
   - **必需**：读取 plan.md，获取技术栈、架构和文件结构
   - **如果存在**：读取 data-model.md，获取实体及其关系
   - **如果存在**：读取 contracts/，获取 API 规格和测试要求
   - **如果存在**：读取 research.md，获取技术决策和约束
   - **如果存在**：读取 .specify/memory/constitution.md，获取治理约束
   - **如果存在**：读取 quickstart.md，获取集成场景

4. **项目初始化验证**：
   - **必需**：根据实际项目设置创建/验证忽略文件：

   **检测与创建逻辑**：
   - 检查以下命令是否成功执行，以判断该仓库是否为 git 仓库（如果是，则创建/验证 .gitignore）：

     ```sh
     git rev-parse --git-dir 2>/dev/null
     ```

   - 检查是否存在 Dockerfile* 或 plan.md 中包含 Docker → 创建/验证 .dockerignore
   - 检查是否存在 .eslintrc* → 创建/验证 .eslintignore
   - 检查是否存在 eslint.config.* → 确保配置中的 `ignores` 条目覆盖必需的模式
   - 检查是否存在 .prettierrc* → 创建/验证 .prettierignore
   - 检查是否存在 .npmrc 或 package.json → 创建/验证 .npmignore（如果要发布）
   - 检查是否存在 terraform 文件（*.tf）→ 创建/验证 .terraformignore
   - 检查是否需要 .helmignore（存在 helm charts）→ 创建/验证 .helmignore

   **如果忽略文件已存在**：验证它包含必要模式，仅追加缺失的关键模式
   **如果忽略文件缺失**：为检测到的技术创建包含完整模式集的忽略文件

   **按技术分类的通用模式**（来自 plan.md 技术栈）：
   - **Node.js/JavaScript/TypeScript**：`node_modules/`、`dist/`、`build/`、`*.log`、`.env*`
   - **Python**：`__pycache__/`、`*.pyc`、`.venv/`、`venv/`、`dist/`、`*.egg-info/`
   - **Java**：`target/`、`*.class`、`*.jar`、`.gradle/`、`build/`
   - **C#/.NET**：`bin/`、`obj/`、`*.user`、`*.suo`、`packages/`
   - **Go**：`*.exe`、`*.test`、`vendor/`、`*.out`
   - **Ruby**：`.bundle/`、`log/`、`tmp/`、`*.gem`、`vendor/bundle/`
   - **PHP**：`vendor/`、`*.log`、`*.cache`、`*.env`
   - **Rust**：`target/`、`debug/`、`release/`、`*.rs.bk`、`*.rlib`、`*.prof*`、`.idea/`、`*.log`、`.env*`
   - **Kotlin**：`build/`、`out/`、`.gradle/`、`.idea/`、`*.class`、`*.jar`、`*.iml`、`*.log`、`.env*`
   - **C++**：`build/`、`bin/`、`obj/`、`out/`、`*.o`、`*.so`、`*.a`、`*.exe`、`*.dll`、`.idea/`、`*.log`、`.env*`
   - **C**：`build/`、`bin/`、`obj/`、`out/`、`*.o`、`*.a`、`*.so`、`*.exe`、`*.dll`、`autom4te.cache/`、`config.status`、`config.log`、`.idea/`、`*.log`、`.env*`
   - **Swift**：`.build/`、`DerivedData/`、`*.swiftpm/`、`Packages/`
   - **R**：`.Rproj.user/`、`.Rhistory`、`.RData`、`.Ruserdata`、`*.Rproj`、`packrat/`、`renv/`
   - **通用**：`.DS_Store`、`Thumbs.db`、`*.tmp`、`*.swp`、`.vscode/`、`.idea/`

   **工具特定模式**：
   - **Docker**：`node_modules/`、`.git/`、`Dockerfile*`、`.dockerignore`、`*.log*`、`.env*`、`coverage/`
   - **ESLint**：`node_modules/`、`dist/`、`build/`、`coverage/`、`*.min.js`
   - **Prettier**：`node_modules/`、`dist/`、`build/`、`coverage/`、`package-lock.json`、`yarn.lock`、`pnpm-lock.yaml`
   - **Terraform**：`.terraform/`、`*.tfstate*`、`*.tfvars`、`.terraform.lock.hcl`
   - **Kubernetes/k8s**：`*.secret.yaml`、`secrets/`、`.kube/`、`kubeconfig*`、`*.key`、`*.crt`

5. 解析 tasks.md 结构并提取：
   - **任务阶段**：Setup、Tests、Core、Integration、Polish
   - **任务依赖**：串行与并行的执行规则
   - **任务详情**：ID、描述、文件路径、并行标记 [P]
   - **执行流程**：顺序与依赖要求

6. 按照任务计划执行实现：
   - **逐阶段执行**：完成每个阶段后再进入下一个阶段
   - **遵守依赖关系**：按顺序运行串行任务，并行任务 [P] 可以一起运行
   - **遵循 TDD 方式**：在对应的实现任务之前执行测试任务
   - **基于文件的协调**：涉及相同文件的任务必须串行运行
   - **验证检查点**：在继续之前验证每个阶段已完成

7. 实现执行规则：
   - **先做初始化**：初始化项目结构、依赖、配置
   - **测试先于代码**：如果你需要为契约、实体和集成场景编写测试
   - **核心开发**：实现模型、服务、CLI 命令、端点
   - **集成工作**：数据库连接、中间件、日志、外部服务
   - **打磨与验证**：单元测试、性能优化、文档

8. 进度跟踪与错误处理：
   - 每个任务完成后报告进度
   - 如果任何非并行任务失败，中止执行
   - 对于并行任务 [P]，继续执行成功的任务，报告失败的任务
   - 提供清晰的错误消息及其上下文以便调试
   - 如果实现无法继续，建议后续步骤
   - **重要**：对于已完成的任务，确保在任务文件中将其标记为 [X]。

9. 完成验证：
   - 验证所有必需任务均已完成
   - 检查已实现的功能与原始规格说明一致
   - 验证测试通过且覆盖率满足要求
   - 确认实现遵循技术方案

注意：本命令假定 tasks.md 中已存在完整的任务分解。如果任务不完整或缺失，建议先运行 `$speckit-tasks` 重新生成任务清单。

## 强制执行的后置钩子

**在向用户报告完成之前，你必须完整地执行本节。**

检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果它不存在，或 `hooks.after_implement` 下没有注册任何钩子，跳转到完成报告。
- 如果存在，读取它并查找 `hooks.after_implement` 键下的条目。
- 如果 YAML 无法解析或无效，不要静默跳过：告知用户 `.specify/extensions.yml` 无法读取（附上解析器错误），并且未检查任何钩子，包括其中注册的任何强制（`optional: false`）钩子，然后继续进入完成报告。
- 过滤掉 `enabled` 显式为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为启用。
- 对于每个剩余钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或者该字段为 null/空，则将该钩子视为可执行
  - 如果钩子定义了非空 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现
- 从钩子命令名构造命令调用时，将点（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对每个可执行钩子，根据其 `optional` 标志输出以下内容：
  - **强制钩子**（`optional: false`）——**你必须为每个强制钩子输出 `EXECUTE_COMMAND:`**：
    ```
    ## 扩展钩子

    **自动钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}
    ```
    在输出上面的代码块之后，你**必须**真正调用该钩子并等待其结束，然后才能继续。以你在本 agent/会话中运行该命令的相同方式运行它（实际调用可能不同于上面展示的字面 `{command}` id，例如 skills 模式下的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 运行它）。仅输出该代码块并不会真正运行钩子。
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示：{prompt}
    执行方式：`/{command}`
    ```

## 完成报告

以已完成工作的摘要报告最终状态。

## 完成标准

- [ ] tasks.md 中的所有任务均已完成并标记为 `[X]`
- [ ] 已针对规格说明、技术方案和测试覆盖率完成实现验证
- [ ] 扩展钩子已按上文「强制执行的后置钩子」中的规则分派或跳过
- [ ] 已向用户报告完成情况并附带已完成工作的摘要
