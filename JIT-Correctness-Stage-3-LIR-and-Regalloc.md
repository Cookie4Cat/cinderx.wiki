# JIT Correctness Stage 3 - LIR and Regalloc

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，HIR 到 LIR 的 lowering 和寄存器分配要怎么证明“这一层没有把语义改坏”。

## 这一层要证明什么

- lowering 前后语义一致
- liveness 正确
- spill / reload 后语义不变
- calling convention 正确
- deopt metadata 仍和低层指令位置对齐

## 这一层最容易出的错

- liveness 错
- spill / reload 错
- fixed register / scratch register 冲突
- calling convention 错
- branch lowering 错
- metadata 和指令位置脱节

## 工程上的证明策略

- lowering 规则按 opcode / shape 单独审查
- regalloc 重点证明“约束满足 + 语义保持”，不是“分配最优”
- 每个 lowering 模板都说明：
  - 输入语义
  - 输出 LIR 序列
  - clobber 集合
  - 寄存器和栈约束

## 机器检查

这一层必须明确一个现状：

- 当前仓库没有一个语义级的 LIR verifier
- 现有 `cinderx/Jit/lir/verify.h` 里的 `verifyPostRegAllocInvariants()` 只覆盖很窄的 post-regalloc 不变量

所以这里要把它标成：

- 可依赖的现有窄检查
- 已知 gap

而不是把“LIR verifier”写成已经完整存在的能力。

现阶段最低机器检查是：

- post-regalloc invariants 检查
- calling convention / clobber 检查
- deopt metadata 对齐检查

## 最低测试

- LIR 结构测试
- postalloc 测试
- backend / codegen 定向测试
- 高压寄存器场景测试

## 额外注意

Stage 3 最大的现实风险不是“lowering 看起来不优雅”，而是：

- 你以为已经有 verifier 兜底
- 实际上只有一条很窄的不变量检查

所以这一层目前更依赖：

- 保守 lowering
- 有针对性的 postalloc / backend 测试
- 后续把语义级 LIR verifier 作为明确补强项
