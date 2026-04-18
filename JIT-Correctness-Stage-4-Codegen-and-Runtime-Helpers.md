# JIT Correctness Stage 4 - Codegen and Runtime Helpers

这一层要证明的是：生成的机器码和调用的 runtime helper，与上层语义等价，并遵守平台 ABI。

## 这一层要保持什么

- helper 语义正确
- stack alignment 正确
- 参数传递和返回值约定正确
- callee-saved / caller-saved 保存规则正确
- fallback / slow path / exception path 正确

## 这层最容易出的错

- ABI 错
- stack alignment 错
- helper 返回值或异常行为错
- 条件跳转 / patching 错
- ARM / x86 平台差异错
- helper 看起来等价，但异常时机或 refcount 不等价

## 工程上的证明策略

- 每个 helper 都要有明确 contract：
  - 输入
  - 输出
  - 异常行为
  - refcount 行为
  - 是否可能执行 Python 代码
- 每个 codegen 模板都要说明：
  - 用哪些寄存器
  - 栈布局
  - 失败分支去哪
  - deopt/fallback 怎么接

## 机器检查

- backend / codegen verifier
- ABI/self-check
- stack alignment assert
- metadata/frame header 一致性检查

## 最低测试

- backend/codegen tests
- helper 单测
- 跨架构执行测试
- 异常/slow path/fallback 测试
- release + debug 都跑
