# JIT Correctness Cross-Layer - Inliner Correctness

这页只讨论一个范围：`ARM + CPython 3.14 + cinderx` 下，inliner 为什么天然是跨层正确性问题，以及当前最少要检查什么。

## 为什么 inliner 不属于单层话题

inliner 不只是 HIR 里的一个局部 rewrite。

它通常会同时碰到：

- Stage 1
  - preload / 已知事实是否仍成立
- Stage 2
  - CFG、SSA、Guard、FrameState、Deopt 关系是否仍成立
- Stage 3 / 4
  - lowering、metadata、helper 接线是否还能承接内联后的形状
- Stage 5
  - deopt、frame 恢复、traceback、监控状态是否还能解释内联后的执行

所以它应该被当成跨层方法论问题，而不是某一层自己关门处理。

## 最低检查问题

每个 inliner 改动至少要回答：

1. 被内联前依赖哪些 guard / metadata / calling context？
2. 内联后这些前提是被保留、被重建，还是被丢弃？
3. 内联后 deopt 的 resume 位置和 frame 语义是否仍成立？
4. instrumentation、traceback、`sys.monitoring` 等可观察行为是否仍可解释？
5. 后续 lowering / codegen 是否还能识别并正确消费新的形状？

## 当前先占位的最低落地要求

在没有单独 inliner correctness framework 之前，先要求：

- inliner 相关改动必须显式写出跨层影响
- 必须补端到端 deopt / frame / traceback 相关测试
- 必须说明内联后的 metadata chain-of-custody 是否完整

这页先做方法论占位；后续再细化成更具体的 proof obligations。
