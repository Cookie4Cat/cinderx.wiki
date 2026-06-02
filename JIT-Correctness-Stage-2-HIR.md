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
- type fact 的构造本身是否安全：构造它（例如对缓存指针 `Type::fromObject` 定型）是否解引用了一个有效性要靠下游运行时 guard 才成立的值。type fact 不仅使用要被 guard 支配，构造也不能依赖编译期尚未成立的前提，这类值编译期只能按不透明 `CPtr` 常量搬运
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

## Refcount-sensitive HIR 测试模板

不是每个 PR 都需要 refcount 专项测试。只有当改动触到下面任一类风险时，才把它升级为 refcount-sensitive：

- 改变 HIR value 的 `Borrowed/Owned` 关系
- 改变 `refcount insertion` 能看到的 HIR 形状或 use-def 关系
- 新增、删除或重排可能 `may-raise` 的 helper / runtime call
- 改变 incref / decref lowering、fast path、fallback 或 helper call 顺序
- 改变 container mutation、element replacement、attribute store 等会转移对象所有权的路径
- 让 fast path 在 deopt 前后持有 live owned refs
- 特别处理 immortal object 的 incref / decref skip path

一旦触发 refcount-sensitive，测试不要求机械全跑，但必须覆盖和改动相关的模式：

- debug build refleak-style test
- borrowed ref 被误当 owned ref 的负例
- owned ref 被误当 borrowed ref 的 early-free / leak 负例
- may-raise helper 在 incref / decref 前后的异常路径
- mortal sentinel object 路径，例如带 `__del__`、weakref callback 或可观察 cleanup 的对象
- immortal object incref / decref skip path
- container mutation during helper / fallback

immortal object 测试不能单独作为 refcount 正确性的唯一证据。PEP 683 明确 immortal object 是 CPython 内部实现细节，`Py_INCREF()` / `Py_DECREF()` 对 immortal 对象会 no-op，且“如何识别 immortal、哪些对象 immortal、哪些内存管理动作被跳过”都可能随版本变化。因此如果测试覆盖 immortal skip path，也应该同时覆盖一个 mortal sentinel object 路径，避免 immortal no-op 掩盖 owned / borrowed 错误。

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
- refcount-sensitive 改动的专项测试
- 端到端执行测试

## 额外注意

如果一个 HIR pass 说不清：

- 自己依赖哪些前提
- 自己保持哪些不变量
- 自己和 refcount insertion 的关系

那通常说明它还没有收敛到可上线的形状。
