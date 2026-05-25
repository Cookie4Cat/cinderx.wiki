# JIT Correctness Stage 4 - Codegen and Runtime Helpers

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，codegen 和 runtime helper 这一层要怎么证明“机器码和 helper 调用没有把上层语义改坏”。

## 这一层要证明什么

- helper 语义正确
- stack alignment 正确
- 参数传递和返回值约定正确
- callee-saved / caller-saved 保存规则正确
- fallback / slow path / exception path 正确

## 这一层最容易出的错

- ABI 错
- stack alignment 错
- helper 返回值或异常行为错
- 条件跳转 / patching 错
- ARM 平台约束处理错
- helper 看起来等价，但异常时机或引用行为不等价

## 工程上的证明策略

- 每个 helper 都写清 contract：
  - 输入
  - 输出
  - 异常行为
  - 引用行为
  - 是否可能执行 Python 代码
- 每个 codegen 模板都写清：
  - 使用哪些寄存器
  - 栈布局
  - 失败分支去哪
  - deopt / fallback 怎么接

Stage 4 也是 chain-of-custody 很重的一层：

- Stage 2 / 3 建立的 metadata
- 到这里开始真正变成机器码和 helper 协议

## 机器检查

- backend / codegen 检查
- ABI / self-check
- stack alignment assert
- metadata / frame header 一致性检查

## 最低测试

- backend / codegen tests
- helper 单测
- ARM 执行测试
- 异常 / slow path / fallback 测试
- `release + debug` 都跑

## 额外注意

Stage 4 的高风险点不是“模板多不多”，而是：

- 一旦 helper contract 写错
- 或者 ABI / metadata 接错
- 上游每一层的正确前提都会在这里一次性失效
