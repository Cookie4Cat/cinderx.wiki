# JIT Correctness Cross-Layer - Chain of Custody

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，某一层建立的语义前提、metadata 和恢复信息，如何在后续各层里持续被保留、验证和消费。

## 这个话题在解决什么问题

很多 JIT bug 不是单层规则写错，而是 custody 断了：

- Stage 1 建立了一个前提
- Stage 2 看起来也没破坏
- Stage 3 / 4 在 lowering、寄存器分配、helper 接线里把它悄悄丢了
- Stage 5 deopt、frame 恢复或 instrumentation 激活时才真正暴露

所以 `chain-of-custody` 的目标不是再发明一套新理论，而是要求每个跨层前提都能回答：

- 它从哪里来
- 以什么形式存在
- 谁在继续保它
- 谁最终消费它
- 失效时怎么回退

## 哪些东西必须做 custody

当前最值得先盯的对象是：

- preload 产生的推断
- HIR 中的 `Guard` / `FrameState` / `Deopt` 相关 metadata
- type / refinement / alias 相关前提
- LIR / codegen 中仍需保留给 deopt 和 frame 恢复的信息
- runtime helper contract 里承诺的异常、引用和 fallback 语义

## 设计说明模板

只要一个优化跨层，就要求在设计说明里补一段 custody 表，至少写清：

1. `建立点`
   - 这个前提是在哪一层建立的
2. `表达形式`
   - 它当前是 guard、metadata、frame state、type/refinement，还是 helper contract
3. `传递路径`
   - 后续经过哪些层
4. `保持方式`
   - 下一层是原样保留、改写成等价形式，还是拆成多个前提
5. `消费点`
   - 最终是哪一层真正依赖它
6. `失效处理`
   - 如果前提不再成立，怎么 deopt、fallback 或回退解释器

## 常用链路表

review 一个跨层优化时，可以把前提按下面这条链路摊开：

```text
CPython predicate
-> bytecode / specialized opcode
-> BytecodeInstruction 解释
-> builder guard / preload fact
-> HIR type fact / simplify
-> LIR lowering / runtime helper
-> deopt / FrameState / refcount
-> end-to-end semantic test
```

每一箭头都要能回答：前提是原样传递、被收窄、被放宽，还是被拆成了多个更具体的前提。放宽前提时，必须指出剩余语义由哪一层继续承担，并用负例证明。

## 评审 checklist

做 code review 时，至少逐项问下面这些问题：

- 这个优化有没有建立新的跨层前提？
- 这个前提有没有明确的 owner？
- 下一层还能不能看见这个前提？
- 如果下一层把它改写了，改写前后是否真的等价？
- 最终消费点有没有显式依赖这个前提，而不是“碰巧工作”？
- 前提失效时，回退路径是否仍完整？
- telemetry 或测试里，能不能看出这条路径真的被走到？

只要其中有一项答不稳，这个跨层优化通常就还没收敛。

## 最低机器检查

当前先不要求做成单独 verifier，但至少要做到：

- 在建立点有 assert / predicate
- 在关键传递点有一致性检查
- 在消费点能检查 metadata / frame / helper contract 是否仍对齐

换句话说，custody 不是只靠文档和 review，要尽量把关键节点机器化。

## 最低测试要求

跨层优化至少要补三类测试：

- 正例
  - 证明前提成立时整条链真的跑通
- 负例
  - 证明前提不成立时不会误用
- 端到端恢复测试
  - 证明 deopt / fallback / frame 恢复时，链条最后没有断

如果只有单层文本测试，没有最终消费点测试，通常还不够。

## 当前执行口径

这页先作为跨层方法论的第一版执行口径：

- 每个跨层优化都必须显式写 custody 表
- 每个跨层优化都必须补正例、负例和恢复测试
- 每个跨层优化都必须说明最终消费点和失效回退路径

后续如果这类改动变多，再考虑把它收敛成更正式的跨层 verifier 或提单模板。
