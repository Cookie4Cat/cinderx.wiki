# JIT Correctness Stage 2 - HIR

这一层要证明的是：HIR 变换前后，函数在可观察行为上等价。

## 这一层要保持什么

- 返回值不变
- 异常类型和时机不变
- side effect 顺序不变
- frame state / deopt safepoint 正确
- borrowed / owned / refcount 语义不变

## 这层最容易出的错

- SSA / use-def 错
- type refinement 错
- effect ordering 错
- guard / dominance 错
- frame state / deopt metadata 错
- 删除了“看起来冗余、其实有隐含语义”的指令

## 工程上的证明策略

每个 pass 都要写清：

- 变换规则
- 适用前提
- 依赖的不变量
- 保持的不变量

尤其要审查：

- 是否 pure
- 是否 may-raise
- 是否 depends-on-memory
- 是否 depends-on-exact-position
- 是否 carries deopt/frame metadata
- 是否 result identity matters

默认把 `FrameState`、`Deopt`、`Guard`、`Borrowed/Owned`、`Preloader` 相关指令当高危。

## 机器检查

- SSA / CFG verifier
- type verifier
- frame state / deopt metadata 一致性检查
- pass 内 predicate / assert

## 最低测试

- HIR 文本正例
- HIR 文本负例
- deopt/frame 测试
- refcount 测试
- 端到端执行测试
