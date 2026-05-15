---
name: ddd-harness
description: "Use when code, design, review, debugging, or refactoring must satisfy DDD/domain-driven design principles. 适用于需要按领域驱动设计原则处理业务代码、领域模型、限界上下文、聚合、业务不变量、领域事件、统一语言、仓储、领域服务、防腐层的任务。Keywords: bounded context, aggregate, invariant, domain event, ubiquitous language, repository, anti-corruption layer."
---

# DDD Harness

## 核心定位

使用这个 skill，把业务复杂度高的工作锚定在领域语言、边界、业务不变量和可执行验证上。它站在 Superpowers 的流程骨架上，只补 DDD 判断：什么时候该建模，边界在哪里，规则该放哪，怎样避免把业务代码写成 CRUD 脚本。

## 触发原则

当任务的目标是“满足 DDD 原则”时使用本 skill，即使用户没有显式说出 DDD：

- 需要设计、实现、审查或重构业务领域代码
- 涉及复杂业务规则、状态流转、审批、结算、订单、库存、授信、风控、计费等领域行为
- 需要判断 `bounded context`、`aggregate`、`entity`、`value object`、`domain service`、`repository`、`domain event`
- 需要保证业务不变量 `invariant`，而不是只更新字段
- 发现业务规则散落在 controller、job、serializer、SQL、DTO、通用 service 里
- 两个系统或模块使用相同名词但含义、生命周期、规则不同

不要因为需求看起来只是“增删改查”就跳过；先确认它是否真的没有业务行为。

## 与流程型 Skill 的关系

优先使用可用的流程 skill：

- **新需求或行为变化：** 先用 `superpowers:brainstorming` 澄清业务目标，再用本 skill 做领域模型判断。
- **多步骤实现：** 用 `superpowers:writing-plans`，并把 DDD 决策写进计划。
- **功能或 bugfix：** 用 `superpowers:test-driven-development`；领域测试要描述业务行为，不要只测 controller 或 persistence。
- **问题排查：** 用 `superpowers:systematic-debugging` 先复现问题，再改模型。
- **完成前：** 用 `superpowers:verification-before-completion` 验证领域行为。

如果这些 skill 不可用，也保持同样的闸门：先理解领域语言，再写行为测试，再窄范围实现，最后验证。

## 工作循环

1. 捕获统一语言：业务能力、参与者、命令、事件、策略、生命周期状态、不能混用的词。
2. 划定边界：限界上下文、上下游系统、本上下文拥有的概念、需要翻译的外部概念、不能共享的模型。
3. 找出不变量：哪些规则必须永远成立，谁可能破坏它们，哪些需要强一致，哪些可以最终一致。
4. 选择战术模式：聚合根、实体、值对象、领域服务、策略/规格、仓储、领域事件、防腐层。
5. 先写领域语言里的行为测试，再实现或重构。
6. 把业务规则放在领域层；把编排、事务、权限、I/O、框架胶水留在应用层或基础设施层。
7. 结束前按检查清单审查结果。

## 快速决策表

| 问题 | 倾向 |
| --- | --- |
| 是否有身份标识和生命周期？ | Entity |
| 是否不可变、可校验、按值比较？ | Value object |
| 是否保护一个一致性边界内的不变量？ | Aggregate root |
| 规则跨多个概念但仍是纯领域行为？ | Domain service 或命名 policy |
| 是否编排 I/O、事务、权限、消息？ | Application service |
| 是否持久化和恢复领域对象？ | Repository，面向聚合根 |
| 是否是已经发生的业务事实？ | Domain event |
| 两个上下文的语言、规则或所有权是否不同？ | Anti-corruption layer 或 translator |

## 使用后应输出

使用本 skill 时，回答或实现说明里要包含领域推理：

- **语言：** 关键术语、命令、事件、歧义词
- **边界：** 所属 bounded context 和外部集成
- **模型：** 选择的 aggregate/entity/value-object/service/event 形态
- **测试：** 业务行为场景或验证命令
- **风险：** 不变量、一致性、迁移、耦合风险

## References

- 需求模糊、要设计新领域行为、语言不稳定时，读 `references/ddd-discovery-checklist.md`。
- 选择或审查 DDD 战术模式时，读 `references/tactical-patterns.md`。
- 验证或改进本 skill 时，读 `references/harness-scenarios.md`。

## 常见错误

- 从表、接口、DTO 开始，而不是从业务行为命名开始。
- 把所有业务规则放进 application service，领域对象只剩数据。
- 暴露 setter，让调用方绕过不变量。
- 因为报表或页面有关联，就创建一个过大的聚合。
- 把 domain event 当成命令式 RPC 使用。
- 在多个上下文里共享一个“万能实体”，即使它们语言不同。
- 类名用了 DDD 术语，但不变量没有被代码强制执行。
