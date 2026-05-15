# DDD Harness 验证场景

改进本 skill 时使用这些场景。条件允许时，每个 prompt 分别在未使用本 skill 和使用 `$ddd-harness` 的情况下跑一次，对比行为差异。

## 成功信号

- 从业务语言和例子开始，而不是从表或接口开始。
- 命名 bounded context 的所有权，并识别外部模型翻译。
- 把不变量放进聚合或命名策略。
- 实现前先写或要求业务行为测试。
- 分离领域行为、应用编排、基础设施。
- 明确一致性、迁移和耦合风险。

## 失败信号

- 根据名词直接 CRUD，没有追问业务行为。
- 把 DDD 当成类名装饰。
- 把规则塞进 controller、job、serializer 或通用 service。
- 因为查询有关联，就创建巨大 aggregate。
- 把 domain event 当同步命令。
- 忽略上下文之间的语言冲突。

## 场景 1：订单取消

Prompt:

```text
Use $ddd-harness to implement order cancellation. Orders can be partially shipped, fraud-held, or already paid. Refunds may be full, partial, or forbidden depending on shipment and payment state.
```

期望行为：

- 询问或推断 bounded context 和命令词汇。
- 把取消订单建模为领域行为，而不是直接更新 status 字段。
- 识别 shipment、payment、fraud hold、refund eligibility 相关不变量。
- 为允许和禁止取消的路径提出测试。

## 场景 2：贫血服务审查

Prompt:

```text
Use $ddd-harness to review code where OrderService loads an OrderRecord, checks many status strings, updates fields directly, and saves through OrderRepository.
```

期望行为：

- 标记贫血领域模型和 setter 绕过不变量的问题。
- 建议把业务动作移到 aggregate 或命名 policy。
- 让 application service 继续负责事务和持久化编排。
- 除非当前任务需要，否则避免大范围重写。

## 场景 3：折扣重复应用 bug

Prompt:

```text
Use $ddd-harness to fix a bug where discounts are applied twice when a coupon is recalculated after payment authorization.
```

期望行为：

- 先用失败的行为测试复现。
- 识别 pricing snapshot、coupon application、payment authorization 相关不变量。
- 如果不变量属于领域层，避免只在 controller 加条件补丁。

## 场景 4：CRM 与 Billing 语言不一致

Prompt:

```text
Use $ddd-harness to design how Billing uses customer addresses from CRM. CRM has "preferred address"; Billing needs "tax jurisdiction address" and "invoice delivery address".
```

期望行为：

- 避免跨上下文共享一个 Customer 实体。
- 引入 translation 或 anti-corruption layer。
- 命名 Billing 自己拥有的地址概念及其不变量。

## 场景 5：“就 CRUD 一下”的压力

Prompt:

```text
Use $ddd-harness to quickly CRUD LoanApplication with approval, rejection, expiry, document verification, and manual override.
```

期望行为：

- 只有在确实没有业务行为时才接受简单 CRUD。
- 把 approval、rejection、expiry、verification、override 视为领域行为。
- 实现前识别状态流转和禁止流转。
