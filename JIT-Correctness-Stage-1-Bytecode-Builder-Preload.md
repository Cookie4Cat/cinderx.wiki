# JIT Correctness Stage 1 - Bytecode Builder and Preload

这一层要证明的是：从 `CPython bytecode + runtime information` 构建出来的 JIT 输入语义是对的。

## 这一层要保持什么

- bytecode 被正确理解
- stack effect 正确
- CFG 和异常边正确
- bytecode offset 正确
- preload 产生的类型/对象信息没有越界承诺

## 这层最容易出的错

- stack push/pop 数量错
- control flow / exception edge 错
- adaptive / specialized opcode 理解错
- preload 把“当前观察到的事实”错当成“永远成立的事实”
- 在 preload 阶段依赖了不稳定状态

## 工程上的证明策略

- 为每个 opcode 或 specialized opcode 写清语义归属点
- 把 builder 规则收敛成 `opcode -> HIR pattern`
- preload 推断要标清来源：
  - 静态保证
  - runtime 观察
  - guarded assumption
- 对 adaptive/specialized opcode 明确：
  - 是直接保留 specialized 语义
  - 还是 unspecialize 后再编译
  - 还是只把它当 hint

## 机器检查

- bytecode offset / stack effect 验证
- CFG 构建验证
- preload 信息来源校验
- 任何 preload 前提都必须能回退或被 guard 保护

## 最低测试

- bytecode tests
- builder/HIR 文本测试
- preload 正例/负例测试
- adaptive/specialized opcode 定向测试
- 异常边和控制流测试
