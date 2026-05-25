# JIT Correctness Stage 2 - HIR

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，HIR 及其 passes 要怎么证明“这一层的变换没有把语义改坏”。

## 这一层要证明什么

HIR 变换前后，函数在可观察行为上等价。

这里的可观察行为至少包括：

- 返回值
- 异常类型和时机
- side effect 顺序
- frame state / deopt safepoint
- borrowed / owned / 引用关系

## 这一层最容易出的错

- SSA / use-def 错
- type refinement 错
- effect ordering 错
- guard / dominance 错
- frame state / deopt metadata 错
- 把“看起来冗余”但其实带隐含语义的指令删掉

## 工程上的证明策略

每个 HIR pass 都要写清：

- 变换规则
- 适用前提
- 依赖的不变量
- 保持的不变量

尤其要审查：

- 是否 pure
- 是否 may-raise
- 是否 depends-on-memory
- 是否 depends-on-exact-position
- 是否 carries deopt/frame metadata
- 是否 result identity matters

默认把下面这些当高危对象：

- `FrameState`
- `Deopt`
- `Guard`
- `Borrowed/Owned`
- preload 相关值和前提

## HIR Guard / Deopt Review Checklist

对 HIR 里的 fast path、simplify、lowering 前变换，review 时至少要检查：

- type fact 是否只在对应 guard 保护范围内使用
- guard 是否 dominate 所有依赖这个前提的使用点
- guard miss 时是否有完整 deopt / fallback 路径
- may-raise HIR 是否携带正确 `FrameState`
- helper 替换是否保持异常类型、异常时机和 side effect 顺序
- HIR simplify 是否扩大了 builder / preload 原本建立的前提
- 删除看似冗余的指令前，是否确认它不承载异常、refcount、memory 或 deopt 语义
- refcount insertion 是否仍能理解变换后的 HIR 形状

如果 fast path 的前提比 CPython fast path 更宽，必须用负例证明剩余语义仍由后续 HIR 或 runtime helper 正确处理。

## Refcount 在这一层的归位

`refcount insertion` 属于 Stage 2 的正确性义务。

按现有 pipeline：

- `cinderx/Jit/guide.md`
- `cinderx/Jit/hir/refcount_insertion.md`

它是 HIR 里的最后一个 correctness pass，不是 Stage 5 才开始考虑的独立问题。

这意味着：

- HIR pass 作者必须考虑自己的变换会不会影响后续 refcount insertion
- “先做 HIR 优化，refcount 以后再看”不是成立的工作分界

Stage 5 只再承担 deopt 时 live-reg / 引用一致性这半。

## 机器检查

保持并扩展现有设施：

- HIR SSA verifier
  - `cinderx/Jit/hir/ssa.cpp`
- HIR stats
  - `cinderx/Jit/hir/hir_stats.cpp`
- HIR fixture
  - `cinderx/RuntimeTests/hir_tests`
- 预期更新脚本
  - `cinderx/TestScripts/update_hir_expected.py`

最低机器检查：

- SSA / CFG verifier
- type verifier
- frame state / deopt metadata 一致性检查
- pass 内 predicate / assert

## 最低测试

- HIR 文本正例
- HIR 文本负例
- deopt / frame 测试
- refcount 相关测试
- 端到端执行测试

## 额外注意

如果一个 HIR pass 说不清：

- 自己依赖哪些前提
- 自己保持哪些不变量
- 自己和 refcount insertion 的关系

那通常说明它还没有收敛到可上线的形状。
