# 实现计划：[FEATURE]

**分支**：`[###-feature-name]` | **日期**：[DATE] | **规格**：[link]

**输入**：来自 `/specs/[###-feature-name]/spec.md` 的功能规格

**说明**：此模板由 `$speckit-plan` 命令填写；该命令的定义描述了执行工作流。

## 摘要

[从功能规格中提取：主要需求 + 来自研究的技术方法]

## 技术背景

<!--
  需要执行的操作：用本项目的技术细节替换本节内容。
  此处的结构以建议形式呈现，
  用于指导迭代过程。
-->

**语言/版本**：[例如，Python 3.11、Swift 5.9、Rust 1.75 或 NEEDS CLARIFICATION]

**主要依赖**：[例如，FastAPI、UIKit、LLVM 或 NEEDS CLARIFICATION]

**存储**：[如适用，例如，PostgreSQL、CoreData、文件系统或 N/A]

**测试**：[例如，pytest、XCTest、cargo test 或 NEEDS CLARIFICATION]

**目标平台**：[例如，Linux 服务器、iOS 15+、WASM 或 NEEDS CLARIFICATION]

**项目类型**：[例如，library/cli/web-service/mobile-app/compiler/desktop-app 或 NEEDS CLARIFICATION]

**性能目标**：[领域特定，例如，1000 req/s、10k lines/sec、60 fps 或 NEEDS CLARIFICATION]

**约束**：[领域特定，例如，<200ms p95、<100MB 内存、可离线或 NEEDS CLARIFICATION]

**规模/范围**：[领域特定，例如，10k 用户、1M LOC、50 个页面或 NEEDS CLARIFICATION]

## 项目章程检查

*评审关卡：必须在阶段 0 研究之前通过。在阶段 1 设计之后重新检查。*

[基于项目章程文件确定的评审关卡]

## 项目结构

### 文档（本功能）

```text
specs/[###-feature]/
├── plan.md              # 本文件（$speckit-plan 命令输出）
├── research.md          # 阶段 0 输出（$speckit-plan 命令）
├── data-model.md        # 阶段 1 输出（$speckit-plan 命令）
├── quickstart.md        # 阶段 1 输出（$speckit-plan 命令）
├── contracts/           # 阶段 1 输出（$speckit-plan 命令）
└── tasks.md             # 阶段 2 输出（$speckit-tasks 命令 - 不由 $speckit-plan 创建）
```

### 源代码（仓库根目录）
<!--
  需要执行的操作：用本功能的具体目录结构
  替换下面的占位符目录树。删除未使用的选项，
  并用真实路径（例如 apps/admin、packages/something）
  展开所选结构。交付的技术方案不得包含选项标签。
-->

```text
# [未使用时删除] 选项 1：单项目（默认）
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [未使用时删除] 选项 2：Web 应用（当检测到 "frontend" + "backend" 时）
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [未使用时删除] 选项 3：移动端 + API（当检测到 "iOS/Android" 时）
api/
└── [同上方的 backend]

ios/ 或 android/
└── [平台特定结构：功能模块、UI 流程、平台测试]
```

**结构决策**：[记录所选结构，并引用上文中记录的真实
目录]

## 复杂度追踪

> **仅当项目章程检查存在必须说明理由的违规项时才填写**

| 违规项 | 为何需要 | 更简单的替代方案被否决的原因 |
|-----------|------------|-------------------------------------|
| [例如，第 4 个项目] | [当前需求] | [为什么 3 个项目还不够] |
| [例如，Repository 模式] | [具体问题] | [为什么直接访问数据库还不够] |
