# JIT Correctness Stage 1 - Bytecode, Builder, and Preload

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，bytecode、builder 和 preload 这一层本身要怎么证明没有把语义改坏。

## 第一原则

`preloader` 是唯一允许执行 Python 代码的地方。

这不是风格建议，而是 Stage 1 的硬规则。任何 builder、opcode 处理、早期推断、profile 消费逻辑，只要会执行 Python 代码，就必须明确归入 preload 语义并受 preload 规则约束。

这条规则来自现有文档：

- `cinderx/Docs/Jit/preloading.md`

后续所有 Stage 1 检查，都围绕这条规则展开。

## 这一层要证明什么

- bytecode 被正确解释
- stack effect 正确
- control flow 和异常边正确
- specialized / adaptive opcode 的输入语义被正确消费
- preload 得到的信息来源正确，而且没有越权承诺

## 这一层最容易出的错

- bytecode offset 错
- 栈平衡错
- specialized opcode 解释错
- preload 把运行时观察结果错当成永久事实
- builder 或早期逻辑绕开 preload，私自执行 Python 代码

## 工程上的证明策略

- 先明确每个 opcode 或 specialized opcode 的语义归属点
- builder 规则写成 `opcode -> HIR pattern`
- preload 的每条推断都说明来源：
  - 静态保证
  - runtime 观察
  - guarded assumption
- 任何靠 preload 获得的前提，都必须能被 guard 保住，或者在失效时回退

## Adaptive / Specialized Opcode Checklist

当改动消费 CPython adaptive / specialized opcode 时，除了普通 bytecode 解释正确性，还要显式回答：

- base opcode 是什么，`unspecialize()` 后是否回到正确语义
- inline cache size / stack effect 是否仍按正确 opcode 解释
- oparg 语义是否和 base opcode 一致
- CPython specialization predicate 是什么
- builder / preload 是否把这个 predicate 当成永久事实
- JIT guard 是等价、收窄，还是放宽了 CPython predicate
- predicate 失效时是 deopt、fallback，还是继续走通用 Python 语义
- 未支持的同族 specialized opcode 是否能安全回到 base opcode，而不是 compile-time 失败

这类改动的测试至少应该包含：目标 specialized opcode 的正例、guard miss 负例、异常边，以及 specialized opcode enabled / disabled 的语义等价。

## 机器检查

- bytecode offset 和 stack effect 检查
- builder 产物的 CFG 基本合法性检查
- preload 信息来源检查
- 审查“是否执行 Python 代码”这一条是否仍只发生在 preload

## 测试和现有设施

这层默认保持并扩展现有设施：

- bytecode 相关测试
- `cinderx/RuntimeTests/hir_tests`
- `cinderx/TestScripts/update_hir_expected.py`

最低测试要求：

- bytecode 正例和负例
- builder/HIR 文本测试
- preload 正例和负例
- adaptive / specialized opcode 定向测试
- 异常边和控制流测试

## 额外注意

Stage 1 是后续各层的语义入口。如果这里把事实来源写错，后面 HIR、LIR、codegen 再严都只能在错误前提上继续推理。
