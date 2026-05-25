# JIT Correctness Cross-Layer - Inliner Correctness

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，inliner 为什么天然是跨层正确性问题，以及当前最少要怎么证明它没有把语义改坏。

## 这个话题在解决什么问题

inliner 不是单纯的 HIR 局部 rewrite。

它通常会同时碰到：

- Stage 1
  - preload / 已知事实是否仍成立
- Stage 2
  - CFG、SSA、Guard、FrameState、Deopt 关系是否仍成立
- Stage 3 / 4
  - lowering、metadata、helper 接线是否还能承接内联后的形状
- Stage 5
  - deopt、frame 恢复、traceback、监控状态是否还能解释内联后的执行
- Stage 6
  - 从 Python 用户视角看，内联前后是否仍可观察等价

所以它应该被当成跨层方法论问题，而不是某一层自己关门处理。

## 哪些东西最容易在 inliner 里出错

- 被调函数入口前提在内联后丢失
- guard / metadata 被简化后不再等价
- inline 之后的 `FrameState` / `Deopt` 位置不再能恢复
- traceback / frame 语义和原始调用边界不一致
- instrumentation / `sys.monitoring` 等可观察行为不再可解释
- 后续 lowering / codegen 没有正确消费内联后的新形状

## 设计说明模板

每个 inliner 相关改动至少写清下面这张表：

1. `内联边界`
   - 谁调谁
   - 原来的调用边界是什么
2. `入口前提`
   - 被调函数依赖哪些 guard、metadata、calling context、known facts
3. `内联后保留方式`
   - 这些前提是被保留、被重建，还是被丢弃
4. `deopt / frame 语义`
   - 内联后 resume 位置和 frame 语义如何保持
5. `可观察行为`
   - traceback、profiling、`sys.monitoring`、异常时机是否仍成立
6. `后续消费点`
   - lowering / codegen / runtime helper 如何继续消费这些信息
7. `失效处理`
   - 一旦前提不再成立，怎么 deopt、fallback 或回退解释器

## 评审 checklist

做 code review 时，至少逐项问下面这些问题：

- 这个内联前后的调用边界变化，是否已经显式写出来？
- 被调函数原本依赖的入口前提，内联后还在不在？
- `FrameState` 和 `Deopt` 位置是否仍然足够恢复？
- traceback / frame / instrumentation 语义是否仍然可解释？
- 后续 lowering / codegen 是否真的支持内联后的新形状？
- 一旦 guard 失败或前提失效，回退路径是否仍完整？
- 有没有端到端测试证明内联前后用户可观察行为等价？

只要其中有一项答不稳，这个内联改动通常就还不该放量。

## 最低机器检查

当前先不要求单独做一个 inliner verifier，但至少要做到：

- 内联前提有显式 predicate / assert
- 内联后 `FrameState` / `Deopt` 关系仍有一致性检查
- 后续消费点能检查 metadata / lowering 约束是否仍成立

换句话说，inliner 的跨层正确性不能只靠“测试多跑几次”，关键节点要尽量机器化。

## 最低测试要求

inliner 相关改动至少补三类测试：

- 正例
  - 证明内联真的发生，而且主路径语义正确
- 负例
  - 证明前提不成立时，不会误内联或误使用内联前提
- 端到端恢复测试
  - 证明 deopt / frame / traceback / monitoring 路径仍正确

如果只有 HIR 形状测试，没有最终可观察行为测试，通常还不够。

## 当前执行口径

在没有更完整 inliner correctness framework 之前，先要求：

- 每个 inliner 改动都必须显式写出跨层影响
- 必须补端到端 deopt / frame / traceback 相关测试
- 必须说明内联后的 metadata 和前提 chain-of-custody 是否完整
- 必须说明最终消费点和失效回退路径

这页先作为第一版执行口径；后续再迭代成更细的 proof obligations。
