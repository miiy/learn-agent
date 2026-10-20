---
name: "speckit-specify"
description: "根据自然语言的功能描述，创建或更新功能规格说明。"
compatibility: "Requires spec-kit project structure with .specify/ directory"
metadata:
  author: "github-spec-kit"
  source: "templates/commands/specify.md"
---


## 用户输入

```text
$ARGUMENTS
```

在继续之前，你**必须**考虑用户输入（如果非空）。

## 执行前检查

**检查扩展钩子（规格化之前）**：
- 检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果存在，读取它，查找 `hooks.before_specify` 键下的条目
- 如果 YAML 无法解析或格式非法，不要静默跳过：告诉用户无法读取 `.specify/extensions.yml`（附上解析器错误），并且没有检查任何钩子，包括其中注册的强制钩子（`optional: false`），然后正常继续
- 过滤掉 `enabled` 显式为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为启用。
- 对每个剩余钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或该字段为 null/空，视为可执行钩子
  - 如果钩子定义了非空的 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现
- 当根据钩子命令名构造命令调用时，把点（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对每个可执行钩子，根据其 `optional` 标志输出以下内容：
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选前置钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示词：{prompt}
    执行方式：`/{command}`
    ```
  - **强制钩子**（`optional: false`）：
    ```
    ## 扩展钩子

    **自动前置钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}

    继续前往执行提纲（Outline）之前，等待钩子命令返回结果。
    ```
    输出上述代码块之后，你**必须**真正调用该钩子并等待其结束，才能继续。调用方式与你在本 agent／会话中自行运行该命令的方式相同（实际调用形式可能与上面展示的字面 `{command}` id 不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 方式运行）。仅输出代码块并不会执行钩子。
- 如果没有注册钩子，或 `.specify/extensions.yml` 不存在，静默跳过

## 执行提纲

用户在触发消息中、`$speckit-specify` 之后输入的文本**就是**功能描述。即使 `$ARGUMENTS` 在下方原样出现，也要假定你在本对话中始终能拿到它。除非用户给的是空命令，否则不要要求用户重复。

根据该功能描述，执行以下操作：

1. **生成简洁的短名**（2-4 个单词）用于该功能：
   - 分析功能描述，提取最有意义的关键词
   - 创建一个能体现功能本质的 2-4 词短名
   - 尽量使用「动作-名词」格式（例如 "add-user-auth"、"fix-payment-bug"）
   - 保留技术术语与缩写（OAuth2、API、JWT 等）
   - 保持简洁，但要有足够描述性，能一眼看出功能是什么
   - 示例：
     - "I want to add user authentication" → "user-auth"
     - "Implement OAuth2 integration for the API" → "oauth2-api-integration"
     - "Create a dashboard for analytics" → "analytics-dashboard"
     - "Fix payment processing timeout bug" → "fix-payment-timeout"

2. **创建分支**（可选，通过钩子）：

   如果上面的执行前检查中某个 `before_specify` 钩子成功运行，它会创建／切换到一个 git 分支，并输出包含 `BRANCH_NAME` 与 `FEATURE_NUM` 的 JSON。记下这些值以供参考，但分支名**不**决定 spec 目录名。

   如果用户显式提供了 `GIT_BRANCH_NAME`，把它原样传给钩子，让分支脚本用该值作为确切的分支名（跳过所有前后缀生成逻辑）。

3. **创建 spec 功能目录**：

   除非用户显式提供 `SPECIFY_FEATURE_DIRECTORY`，否则 spec 都放在默认的 `specs/` 目录下。

   **`SPECIFY_FEATURE_DIRECTORY` 的解析顺序**：
   1. 如果用户显式提供了 `SPECIFY_FEATURE_DIRECTORY`（例如通过环境变量、参数或配置），按原样使用
   2. 否则，在 `specs/` 下自动生成：
      - 检查 `.specify/init-options.json` 中的 `feature_numbering`（首选）或 `branch_numbering`（已废弃，仅用于迁移——未来版本将移除）
      - 如果为 `"timestamp"`：前缀为 `YYYYMMDD-HHMMSS`（当前时间戳）
      - 如果为 `"sequential"` 或缺失：前缀为 `NNN`（扫描 `specs/` 下已有目录后，取下一个可用的 3 位数字）
      - 构造目录名：`<prefix>-<short-name>`（例如 `003-user-auth` 或 `20260319-143022-user-auth`）
      - 把 `SPECIFY_FEATURE_DIRECTORY` 设为 `specs/<directory-name>`
      - 如果使用了 `branch_numbering`（且 `feature_numbering` 缺失），输出一行警告："⚠️ `branch_numbering` in init-options.json is deprecated. Rename to `feature_numbering`."

   **创建目录与 spec 文件**：
   - `mkdir -p SPECIFY_FEATURE_DIRECTORY`
   - 通过 Spec Kit 的预设／模板解析栈解析出当前生效的 `spec-template`（等价于 `specify preset resolve spec-template`）
   - 把解析到的 `spec-template` 文件复制为 `SPECIFY_FEATURE_DIRECTORY/spec.md`，作为起点
   - 把 `SPEC_FILE` 设为 `SPECIFY_FEATURE_DIRECTORY/spec.md`
   - 把解析后的路径持久化到 `.specify/feature.json`：
     ```json
     {
       "feature_directory": "<resolved feature dir>"
     }
     ```
     写入实际解析出的目录路径值（例如 `specs/003-user-auth`），而不是字面字符串 `SPECIFY_FEATURE_DIRECTORY`。
     这样下游命令（`$speckit-plan`、`$speckit-tasks` 等）无需依赖 git 分支命名约定，就能定位功能目录。

   **重要**：
   - 每次 `$speckit-specify` 调用只能创建一个功能
   - spec 目录名与 git 分支名相互独立——它们可以相同，但那属于用户的选择
   - spec 目录与文件始终由本命令创建，绝不由钩子创建

4. 加载解析到的当前生效 `spec-template` 文件，理解必需章节。

5. **如果存在**：加载 `.specify/memory/constitution.md`，获取项目原则与治理约束。

6. 遵循以下执行流程：
   1. 从参数中解析用户描述
      如果为空：报错 "No feature description provided"
   2. 从描述中提取关键概念
      识别：参与者、动作、数据、约束
   3. 对不清晰的部分：
      - 基于上下文与行业标准做出有依据的推测
      - 仅在以下情况使用 [NEEDS CLARIFICATION: 具体问题] 标记：
        - 该选择会显著影响功能范围或用户体验
        - 存在多种合理解释，且影响不同
        - 不存在合理的默认值
      - **限制：最多 3 个 [NEEDS CLARIFICATION] 标记**
      - 按影响优先级排序澄清项：范围 > 安全／隐私 > 用户体验 > 技术细节
   4. 填写「用户场景与测试」章节
      如果没有清晰的用户流程：报错 "Cannot determine user scenarios"
   5. 生成功能需求
      每条需求都必须可测试
      对未指定的细节使用合理的默认值（在「假设」章节记录这些假设）
   6. 定义成功标准
      创建可度量、与技术无关的结果
      同时包含定量指标（时间、性能、数量）与定性衡量（用户满意度、任务完成度）
      每条标准都必须能在不涉及实现细节的情况下验证
   7. 识别关键实体（如果涉及数据）
   8. 返回：SUCCESS（spec 已可用于规划）

7. 使用模板结构把规格说明写入 SPEC_FILE，用从功能描述（参数）中得出的具体细节替换占位符，同时保持章节顺序与标题不变。

8. **规格质量校验**：写完初版 spec 后，按质量准则校验它：

   a. **创建规格质量检查清单**：在 `SPECIFY_FEATURE_DIRECTORY/checklists/requirements.md` 生成一个检查清单文件，使用检查清单模板结构，包含以下校验项：

      ```markdown
      # 规格质量检查清单：[FEATURE NAME]

      **目的**：在进入规划之前，校验规格的完整性与质量
      **创建日期**：[DATE]
      **功能**：[链接到 spec.md]

      ## 内容质量

      - [ ] 不含实现细节（语言、框架、API）
      - [ ] 聚焦用户价值与业务需求
      - [ ] 面向非技术干系人撰写
      - [ ] 所有必需章节均已完成

      ## 需求完整性

      - [ ] 不再残留 [NEEDS CLARIFICATION] 标记
      - [ ] 需求可测试且无歧义
      - [ ] 成功标准可度量
      - [ ] 成功标准与技术无关（不含实现细节）
      - [ ] 所有验收场景均已定义
      - [ ] 已识别边界情况
      - [ ] 范围边界清晰
      - [ ] 已识别依赖与假设

      ## 功能就绪度

      - [ ] 所有功能需求都有清晰的验收标准
      - [ ] 用户场景覆盖主要流程
      - [ ] 功能满足成功标准中定义的可度量结果
      - [ ] 没有实现细节泄漏到规格中

      ## 备注

      - 标记为未完成的条目，需要在 `$speckit-clarify` 或 `$speckit-plan` 之前更新 spec
      ```

   b. **运行校验检查**：逐条对照检查清单评审 spec：
      - 对每一项，判断通过还是失败
      - 记录发现的具体问题（引用相关 spec 章节）

   c. **处理校验结果**：

      - **如果所有条目通过**：把检查清单标记为完成，进入「执行后强制钩子」章节

      - **如果条目失败（[NEEDS CLARIFICATION] 除外）**：
        1. 列出失败条目与具体问题
        2. 更新 spec 以解决每个问题
        3. 重新运行校验，直到所有条目通过（最多 3 轮）
        4. 如果 3 轮后仍然失败，把遗留问题记录在检查清单备注中，并警告用户

      - **如果仍有 [NEEDS CLARIFICATION] 标记**：
        1. 从 spec 中提取所有 [NEEDS CLARIFICATION: ...] 标记
        2. **限制检查**：如果标记超过 3 个，只保留最关键的 3 个（按范围／安全／UX 影响），其余做出有依据的推测
        3. 对每个需要澄清的点（最多 3 个），用以下格式向用户展示选项：

           ```markdown
           ## 问题 [N]：[主题]

           **上下文**：[引用相关 spec 章节]

           **我们需要知道**：[NEEDS CLARIFICATION 标记中的具体问题]

           **建议答案**：

           | 选项 | 回答 | 影响 |
           |--------|--------|--------------|
           | A      | [第一个建议答案] | [这对功能意味着什么] |
           | B      | [第二个建议答案] | [这对功能意味着什么] |
           | C      | [第三个建议答案] | [这对功能意味着什么] |
           | 自定义 | 提供你自己的答案 | [说明如何提供自定义输入] |

           **你的选择**：_[等待用户回复]_
           ```

        4. **关键——表格格式**：确保 Markdown 表格格式正确：
           - 使用一致的间距，竖线对齐
           - 每个单元格内容两侧留空格：`| Content |` 而不是 `|Content|`
           - 表头分隔行至少 3 个短横线：`|--------|`
           - 在 Markdown 预览中验证表格能正确渲染
        5. 按顺序编号问题（Q1、Q2、Q3——最多 3 个）
        6. 在等待回复之前，把所有问题一起展示
        7. 等待用户对所有问题做出选择（例如 "Q1: A, Q2: Custom - [details], Q3: B"）
        8. 把每个 [NEEDS CLARIFICATION] 标记替换为用户选择或提供的答案，更新 spec
        9. 所有澄清解决后，重新运行校验

   d. **更新检查清单**：每轮校验后，用当前的通过／失败状态更新检查清单文件

## 执行后强制钩子

**在向用户报告完成之前，你必须完成本节。**

检查项目根目录下是否存在 `.specify/extensions.yml`。
- 如果不存在，或 `hooks.after_specify` 下没有注册钩子，跳到「完成报告」。
- 如果存在，读取它，查找 `hooks.after_specify` 键下的条目。
- 如果 YAML 无法解析或格式非法，不要静默跳过：告诉用户无法读取 `.specify/extensions.yml`（附上解析器错误），并且没有检查任何钩子，包括其中注册的强制钩子（`optional: false`），然后继续前往「完成报告」。
- 过滤掉 `enabled` 显式为 `false` 的钩子。没有 `enabled` 字段的钩子默认视为启用。
- 对每个剩余钩子，**不要**尝试解释或求值钩子的 `condition` 表达式：
  - 如果钩子没有 `condition` 字段，或该字段为 null/空，视为可执行钩子
  - 如果钩子定义了非空的 `condition`，跳过该钩子，把条件求值留给 HookExecutor 实现
- 当根据钩子命令名构造命令调用时，把点（`.`）替换为连字符（`-`）。例如 `speckit.git.commit` → `$speckit-git-commit`。
- 对每个可执行钩子，根据其 `optional` 标志输出以下内容：
  - **强制钩子**（`optional: false`）——**每个强制钩子都必须输出 `EXECUTE_COMMAND:`**：
    ```
    ## 扩展钩子

    **自动钩子**：{extension}
    正在执行：`/{command}`
    EXECUTE_COMMAND: {command}
    ```
    输出上述代码块之后，你**必须**真正调用该钩子并等待其结束，才能继续。调用方式与你在本 agent／会话中自行运行该命令的方式相同（实际调用形式可能与上面展示的字面 `{command}` id 不同，例如 skills 模式的 agent 会以 `/skill:speckit-...` 或 `$speckit-...` 方式运行）。仅输出代码块并不会执行钩子。
  - **可选钩子**（`optional: true`）：
    ```
    ## 扩展钩子

    **可选钩子**：{extension}
    命令：`/{command}`
    描述：{description}

    提示词：{prompt}
    执行方式：`/{command}`
    ```

## 完成报告

向用户报告完成情况，包含：
- `SPECIFY_FEATURE_DIRECTORY` ——功能目录路径
- `SPEC_FILE` ——spec 文件路径
- 检查清单结果摘要
- 是否已就绪进入下一阶段（`$speckit-clarify` 或 `$speckit-plan`）

**注意：** 分支创建由 `before_specify` 钩子（git 扩展）负责。spec 目录与文件的创建始终由本核心命令负责。

## 快速准则

- 聚焦用户需要**什么**（WHAT）以及**为什么**（WHY）。
- 避免**如何**实现（HOW）（不要写技术栈、API、代码结构）。
- 面向业务干系人撰写，而不是开发者。
- 不要创建任何内嵌在 spec 里的检查清单。那是一个单独的命令。

### 章节要求

- **必需章节**：每个功能都必须完成
- **可选章节**：仅在相关时包含
- 某章节不适用时，整节删除（不要留 "N/A"）

### 面向 AI 生成

当根据用户提示创建本 spec 时：

1. **做出有依据的推测**：利用上下文、行业标准与常见模式补齐空白
2. **记录假设**：把合理的默认值写进「假设」章节
3. **限制澄清次数**：最多 3 个 [NEEDS CLARIFICATION] 标记——只用于满足以下条件的关键决策：
   - 显著影响功能范围或用户体验
   - 存在多种合理解释且影响不同
   - 缺乏任何合理默认值
4. **澄清优先级**：范围 > 安全／隐私 > 用户体验 > 技术细节
5. **像测试人员一样思考**：任何含糊的需求都应该在 "testable and unambiguous" 检查项上失败
6. **常见需要澄清的领域**（仅在不存在合理默认值时）：
   - 功能范围与边界（包含／排除哪些具体用例）
   - 用户类型与权限（如果可能存在多种冲突解释）
   - 安全／合规要求（当涉及法律／财务重要性时）

**合理默认值的示例**（不要就这些提问）：

- 数据保留：该领域的行业标准做法
- 性能目标：除非特别说明，采用标准 Web／移动应用的预期
- 错误处理：用户友好的提示信息，配合适当的降级
- 认证方式：Web 应用使用标准的基于会话或 OAuth2 方案
- 集成模式：使用适合项目的模式（Web 服务用 REST/GraphQL，库用函数调用，工具用 CLI 参数等）

### 成功标准准则

成功标准必须：

1. **可度量**：包含具体指标（时间、百分比、数量、比率）
2. **与技术无关**：不提及框架、语言、数据库或工具
3. **以用户为中心**：从用户／业务视角描述结果，而不是系统内部
4. **可验证**：在不知道实现细节的情况下也能测试／验证

**好的示例**：

- "Users can complete checkout in under 3 minutes"
- "System supports 10,000 concurrent users"
- "95% of searches return results in under 1 second"
- "Task completion rate improves by 40%"

**不好的示例**（聚焦实现）：

- "API response time is under 200ms"（过于技术化，应改为 "Users see results instantly"）
- "Database can handle 1000 TPS"（实现细节，应使用面向用户的指标）
- "React components render efficiently"（特定于框架）
- "Redis cache hit rate above 80%"（特定于技术）

## 完成条件

- [ ] 规格已写入 `SPEC_FILE`，并已按质量检查清单校验
- [ ] 已按上文「执行后强制钩子」中的规则派发或跳过扩展钩子
- [ ] 已向用户报告完成情况，包含功能目录、spec 文件路径与检查清单结果
