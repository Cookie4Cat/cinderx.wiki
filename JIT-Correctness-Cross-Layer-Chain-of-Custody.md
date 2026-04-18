# JIT Correctness Cross-Layer - Chain of Custody

这页只讨论一个范围：`ARM + CPython 3.14 + cinderx` 下，某一层建立的语义前提、metadata 和恢复信息，如何在后续各层里持续被保留、验证和消费。

## 这个话题在解决什么问题

很多 JIT bug 不是单层规则写错，而是：

- Stage 1 建立了一个前提
- Stage 2 看起来也没破坏
- Stage 3 / 4 在 lowering、寄存器分配、helper 接线里把它悄悄丢了
- Stage 5 deopt 或 frame 恢复时才真正暴露

`chain-of-custody` 讨论的就是这条链是否完整。

## 最低检查问题

每个跨层前提至少要回答：

1. 这个前提是在哪一层建立的？
2. 它的表达形式是什么？
   - guard
   - metadata
   - frame state
   - type/refinement
   - helper contract
3. 下一层是否还看得见它？
4. 下一层有没有把它改写成等价形式？
5. 最终在哪一层真正消费它？
6. 如果前提失效，回退路径是什么？

## 当前最值得先盯的对象

- preload 产生的推断
- HIR 中的 `Guard` / `FrameState` / `Deopt` 相关 metadata
- LIR / codegen 中仍需保留给 deopt 和 frame 恢复的信息
- runtime helper contract 里承诺的异常、引用和 fallback 语义

## 最低落地要求

先不追求做成单独 verifier，先要求每个跨层优化在设计说明里写清：

- 前提在哪一层建立
- 在哪些层继续传递
- 最终在哪一层被消费
- 失败时怎么退回解释器或 deopt

这页先作为方法论占位；后续再细化成更具体的 checklist。
