# [PROJECT_NAME] 项目章程
<!-- 示例：Spec Constitution（规格章程）、TaskFlow Constitution 等 -->

## 核心原则

### [PRINCIPLE_1_NAME]
<!-- 示例：I. 库优先（Library-First） -->
[PRINCIPLE_1_DESCRIPTION]
<!-- 示例：每个功能都以独立库的形式开始；库必须自包含、可独立测试、有文档；必须有明确用途——不允许只做组织结构、没有实际用途的库 -->

### [PRINCIPLE_2_NAME]
<!-- 示例：II. CLI 接口 -->
[PRINCIPLE_2_DESCRIPTION]
<!-- 示例：每个库都通过 CLI 暴露功能；文本输入/输出协议：stdin/args → stdout，错误 → stderr；支持 JSON 与人类可读两种格式 -->

### [PRINCIPLE_3_NAME]
<!-- 示例：III. 测试先行（不可协商） -->
[PRINCIPLE_3_DESCRIPTION]
<!-- 示例：强制 TDD：先写测试 → 用户确认 → 测试失败 → 再实现；严格执行红-绿-重构循环 -->

### [PRINCIPLE_4_NAME]
<!-- 示例：IV. 集成测试 -->
[PRINCIPLE_4_DESCRIPTION]
<!-- 示例：需要集成测试的重点领域：新增库的契约测试、契约变更、服务间通信、共享 schema -->

### [PRINCIPLE_5_NAME]
<!-- 示例：V. 可观测性、VI. 版本管理与破坏性变更、VII. 简单性 -->
[PRINCIPLE_5_DESCRIPTION]
<!-- 示例：文本 I/O 保证可调试性；要求结构化日志；或：MAJOR.MINOR.BUILD 版本格式；或：从简开始，遵循 YAGNI 原则 -->

## [SECTION_2_NAME]
<!-- 示例：附加约束、安全要求、性能标准等 -->

[SECTION_2_CONTENT]
<!-- 示例：技术栈要求、合规标准、部署策略等 -->

## [SECTION_3_NAME]
<!-- 示例：开发工作流、评审流程、质量关卡等 -->

[SECTION_3_CONTENT]
<!-- 示例：代码评审要求、测试关卡、部署审批流程等 -->

## 治理
<!-- 示例：项目章程优先于其他一切实践；修订需要文档、审批与迁移计划 -->

[GOVERNANCE_RULES]
<!-- 示例：所有 PR／评审都必须验证合规性；复杂度必须有正当理由；运行时开发指引见 [GUIDANCE_FILE] -->

**版本**：[CONSTITUTION_VERSION] | **批准日期**：[RATIFICATION_DATE] | **最后修订**：[LAST_AMENDED_DATE]
<!-- 示例：版本：2.1.1 | 批准日期：2025-06-13 | 最后修订：2025-07-16 -->
