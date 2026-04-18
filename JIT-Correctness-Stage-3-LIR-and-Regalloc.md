# JIT Correctness Stage 3 - LIR and Regalloc

这一层要证明的是：HIR 到 LIR 的 lowering 以及寄存器分配，不改变程序语义，也不破坏 machine-level 约束。

## 这一层要保持什么

- lowering 前后语义一致
- liveness 正确
- spill / reload 后语义不变
- calling convention 正确
- deopt metadata 仍与低层指令位置一致

## 这层最容易出的错

- liveness 错
- spill / reload 错
- fixed register / scratch register 冲突
- calling convention 错
- branch lowering 错
- deopt metadata 和指令位置脱节

## 工程上的证明策略

- lowering 规则按 opcode / shape 单独证明
- regalloc 重点证明“约束满足 + 语义保持”，不是“最优”
- 每个 lowering 模板都要说明：
  - 输入语义
  - 输出 LIR 序列
  - clobber 集合
  - 寄存器和栈约束

## 机器检查

- LIR verifier
- post-regalloc verifier
- calling convention / clobber 检查
- deopt metadata 对齐检查

## 最低测试

- LIR 结构测试
- verifier 测试
- postalloc 测试
- backend/codegen 定向测试
- 高压寄存器场景测试
