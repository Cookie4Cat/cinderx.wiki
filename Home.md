# CinderX Optimization Notes

这个 wiki 主要记录两类内容：

- 各个优化分支解决了什么问题
- 在 `CPython 3.14 + CinderX JIT` 上做 benchmark 优化时，哪些方法被证明有效

## 优化方法论

- [JIT Optimization Playbook](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Playbook)
- [JIT Optimization Correctness Contract](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract)
- [Pyperformance + CinderX JIT 跑法](https://github.com/Cookie4Cat/cinderx/wiki/Pyperformance-CinderX-JIT-Runbook)
- [TO_BOOL_BOOL 错误优化反面案例](https://github.com/Cookie4Cat/cinderx/wiki/JIT-TO_BOOL_BOOL-False-Positive)
- [TO_BOOL 分支融合优化](https://github.com/Cookie4Cat/cinderx/wiki/JIT-TO_BOOL-Branch-Fusion)

这页总结了这一轮优化里沉淀下来的流程、判断标准、常见成功模式、常见误区，以及 ARM benchmark tooling 的定位。

## 优化复盘

- [`UNPACK_SEQUENCE` tuple/list fast path 复盘](https://github.com/Cookie4Cat/cinderx/wiki/JIT-UNPACK_SEQUENCE)

记录 `e90e71f5` 的当前结论：20 项筛选没有覆盖 dedicated `unpack_sequence`，但专项 A/B 显示 `11.640 ns -> 2.079 ns`，约 `5.60x`；code size 从 `47,528 B` 到 `86,888 B`，成本可接受。HIR/LIR/机器码 dump 对上 tuple/list exact fast path、长度 guard 和 `UNPACK_SEQUENCE` deopt fallback；semantic probe 未发现已覆盖 case 的 JIT/解释器行为差异。后续按 manual-priority targeted candidate 回放。

## 分支说明

### [codex/opt-store-attr-instance-value-3144-20260427](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-store-attr-instance-value-3144-20260427)
对应优化记录：[JIT: STORE_ATTR_INSTANCE_VALUE](https://github.com/Cookie4Cat/cinderx/wiki/JIT-STORE_ATTR_INSTANCE_VALUE)

单独保存 `STORE_ATTR_INSTANCE_VALUE` 优化：消费 CPython 3.14 inline cache 里的 `type_version + offset`，把 hot instance attribute store 从 `StoreAttrCached` helper cache lookup 降成窄 runtime helper fast path。ARM64 selected pyperformance geomean 约 `1.12x faster`，`richards` / `richards_super` 收益最明显。

### [codex/runtime-tests-cmake](https://github.com/Cookie4Cat/cinderx/tree/codex/runtime-tests-cmake)
补齐 `GCC 14.2 + CMake` 环境下 `RuntimeTests` 的构建与运行链路，用于后续 JIT / HIR / runtime helper 的 focused correctness 验证。

### [codex/attr-instance-value-fast-path](https://github.com/Cookie4Cat/cinderx/tree/codex/attr-instance-value-fast-path)
对应优化记录：[利用 CPython 3.14 的 `LOAD_ATTR_INSTANCE_VALUE` / `STORE_ATTR_INSTANCE_VALUE`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-LOAD_ATTR_INSTANCE_VALUE)

把 `CPython 3.14` 已经识别出的实例字段访问 specialization 真正接进 CinderX，降低 `richards`、`deltablue` 等对象字段访问密集 workload 的通用 attribute runtime 成本。

### [codex/load-attr-method-with-values](https://github.com/Cookie4Cat/cinderx/tree/codex/load-attr-method-with-values)
对应优化记录：[利用 CPython 3.14 的 `LOAD_ATTR_METHOD_WITH_VALUES`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-LOAD_ATTR_METHOD_WITH_VALUES)

把 `CPython 3.14` 的稳定实例方法加载特化接进 CinderX，降低 `richards`、`deltablue` 里反复出现的 method lookup / attr glue 成本。

### [codex/rebind-aware-load-global-guard](https://github.com/Cookie4Cat/cinderx/tree/codex/rebind-aware-load-global-guard)
对应优化记录：[对会重绑定的模块全局使用 exact-type guard](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Rebound-Global-Guards)

针对会被模块函数反复 `STORE_GLOBAL` 重绑定的 heap-object 全局，把 `GuardIs` 收窄成 `GuardType(exact)`，主要解决 `deltablue` 里 `planner` 的 `LOAD_GLOBAL` deopt。

### [codex/binary-op-subtract-int-fast-path](https://github.com/Cookie4Cat/cinderx/tree/codex/binary-op-subtract-int-fast-path)
对应优化记录：[让 `BINARY_OP_SUBTRACT_INT` 在混合数值场景下继续留在 JIT 中执行](https://github.com/Cookie4Cat/cinderx/wiki/JIT-BINARY_OP_SUBTRACT_INT)

针对 `raytrace` 里 `Point.__sub__` 这类热点，把 “硬 guard + deopt” 改成更窄的 subtract helper fast path。

### [codex/meteor-contest-fastpaths](https://github.com/Cookie4Cat/cinderx/tree/codex/meteor-contest-fastpaths)
对应优化记录：[优化 `meteor_contest` 的容器 fast path](https://github.com/Cookie4Cat/cinderx/wiki/JIT-METEOR_CONTEST)

围绕 `meteor_contest:solve()` 里的热点容器操作，接住 `list[:]` full-copy specialization、exact `list[int]` / `list[idx] = value` fast path，并把一元 `min(set/frozenset)` 改写成更窄的 runtime helper。

### [codex/arm-benchmark-tooling](https://github.com/Cookie4Cat/cinderx/tree/codex/arm-benchmark-tooling)
对应方法论记录：[JIT Optimization Playbook](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Playbook)

单独整理 ARM benchmark 辅助脚本，包含真实 `pyperformance` worker 路径和本地到远端的 bench orchestration 工具，方便后续独立维护和清理主工作树。

### [guo/to-bool-branch-fusion](https://github.com/Cookie4Cat/cinderx/tree/guo/to-bool-branch-fusion)
对应优化记录：[TO_BOOL 分支融合优化](https://github.com/Cookie4Cat/cinderx/wiki/JIT-TO_BOOL-Branch-Fusion)

重新实现安全的 `TO_BOOL_BOOL/INT/LIST/STR` 消费，把 `TO_BOOL_* + POP_JUMP_IF_*` 融合成直接条件分支；摘除 `TO_BOOL_ALWAYS_TRUE`，不保留 `TO_BOOL_NONE`。rigorous 小集合里 `deltablue` 约 `5.2%` faster，`chaos` 约 `4.4%` faster，`sqlglot_v2_parse` 约 `2.6%` faster，没有最终候选里稳定超过 `3%` 的回退。

### [arm-fuse-compare-branches](https://github.com/Cookie4Cat/cinderx/tree/arm-fuse-compare-branches)
对应优化记录：[aarch64 Compare-Branch Fusion 优化](https://github.com/Cookie4Cat/cinderx/wiki/JIT-aarch64-Compare-Branch-Fusion)

aarch64 后端 LIR/codegen 优化：把 `Test/BitTest + BranchCC` 融合成单条 ARM 原生 `cbz`/`cbnz`/`tbz`/`tbnz` 指令。重点命中 Python refcount 路径里的 immortal sign-bit 检查（每次 `Py_INCREF`/`Py_DECREF` 都会跑）。Kunpeng 920 上 8/8 pyperformance 用例 median 正向（+0.35% ~ +3.73%），`fannkuch` +3.73% 最显著。richards JIT 输出消除 4647 条指令。

## JIT 优化记录

### [TO_BOOL_BOOL 错误优化反面案例](https://github.com/Cookie4Cat/cinderx/wiki/JIT-TO_BOOL_BOOL-False-Positive)
记录 PR72 中 `TO_BOOL_BOOL` false-positive speedup 的完整复盘：错误 guard 形态如何把 truthy 非 bool 对象误判成 false、为什么 `go` 会接近 `2x faster`、以及后续 JIT 性能验证必须补上的 correctness checklist。

### [TO_BOOL 分支融合优化](https://github.com/Cookie4Cat/cinderx/wiki/JIT-TO_BOOL-Branch-Fusion)
记录 PR72 反面案例之后重新实现的安全优化：把 `TO_BOOL_*` 当成 profile hint，命中时走窄 fast path，miss 时回到 generic `IsTruthy`，再通过 HIR/LIR 分支融合消掉中间 bool materialization。

### [JIT: STORE_ATTR_INSTANCE_VALUE](https://github.com/Cookie4Cat/cinderx/wiki/JIT-STORE_ATTR_INSTANCE_VALUE)
消费 CPython 3.14 `STORE_ATTR_INSTANCE_VALUE` 的 `type_version + inline-value offset`，跳过 CinderX generic attr-cache lookup；`richards`、`richards_super`、`deltablue` 等 store-heavy workload 有稳定收益。

### [利用 CPython 3.14 的 `LOAD_ATTR_INSTANCE_VALUE` / `STORE_ATTR_INSTANCE_VALUE`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-LOAD_ATTR_INSTANCE_VALUE)
把 `CPython 3.14` 已经特化出来的实例字段访问真正保留下来，并在 HIR lowering 时接到专门 helper。

### [利用 CPython 3.14 的 `LOAD_ATTR_METHOD_WITH_VALUES`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-LOAD_ATTR_METHOD_WITH_VALUES)
把 `CPython 3.14` 的稳定方法加载特化接到 CinderX，减少 method lookup / attr glue。

### [对会重绑定的模块全局使用 exact-type guard](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Rebound-Global-Guards)
针对 `deltablue` 的 `planner` 这类重绑定全局，避免无意义的 identity-guard deopt。

### [让 `BINARY_OP_SUBTRACT_INT` 在混合数值场景下继续留在 JIT 中执行](https://github.com/Cookie4Cat/cinderx/wiki/JIT-BINARY_OP_SUBTRACT_INT)
针对 `raytrace` 的混合 `int/float` 减法热点，用更窄的 subtract helper 替代直接 deopt。

### [优化 `meteor_contest` 的容器 fast path](https://github.com/Cookie4Cat/cinderx/wiki/JIT-METEOR_CONTEST)
围绕 `meteor_contest` 的容器热点做一组保守 fast path，总体拿到约 `6.4%` 正式收益。

### [aarch64 Compare-Branch Fusion 优化](https://github.com/Cookie4Cat/cinderx/wiki/JIT-aarch64-Compare-Branch-Fusion)
ARM 专属 LIR / codegen 优化：把"`Test/BitTest` + 条件分支"两条指令融合成 `cbz`/`cbnz`/`tbz`/`tbnz`。重点命中 Python refcount immortal sign-bit 检查。Kunpeng 上 pyperformance 8/8 median 正向，`fannkuch` +3.73%。

### [`UNPACK_SEQUENCE` tuple/list fast path 复盘](https://github.com/Cookie4Cat/cinderx/wiki/JIT-UNPACK_SEQUENCE)
记录 `e90e71f5` 的 targeted unpack 优化复盘：dedicated `unpack_sequence` 上 `5.60x`，compile/code-size 成本可接受；当前证据支持回放原始优化并补齐 focused correctness tests。

## 建议阅读顺序

1. `LOAD_ATTR_INSTANCE_VALUE / STORE_ATTR_INSTANCE_VALUE`
2. `LOAD_ATTR_METHOD_WITH_VALUES`
3. `LOAD_GLOBAL` guard 策略
4. `meteor_contest` 的容器 fast path
5. 数值 benchmark 的 subtract fast path
6. ARM benchmark tooling 和 playbook

## JIT Testing

- [JIT Test Gate Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Test-Gate-Strategy)

## JIT Correctness

- [JIT Correctness Validation Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Validation-Strategy)
- [Cross-Layer - Chain of Custody](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Chain-of-Custody)
- [Cross-Layer - Inliner Correctness](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Inliner)
- [Stage 1 - Bytecode Builder and Preload](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-1-Bytecode-Builder-Preload)
- [Stage 2 - HIR](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-2-HIR)
- [Stage 3 - LIR and Regalloc](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-3-LIR-and-Regalloc)
- [Stage 4 - Codegen and Runtime Helpers](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-4-Codegen-and-Runtime-Helpers)
- [Stage 5 - Deopt Frame and Runtime Reference Consistency](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-5-Deopt-Frame-and-Refcount)
- [Stage 6 - End-to-End Python Semantics](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-6-End-to-End-Python-Semantics)


## 实验归档

- [CPython 3.14 + CinderX JIT 实验归档](https://github.com/Cookie4Cat/cinderx/wiki/JIT-CPython-314-Experiment-Archive)

## 官方优化研究文档

- [CPython 3.14 + CinderX 官方优化研究文档](https://github.com/Cookie4Cat/cinderx/tree/codex/official-cinderx-314-optimization-study-20260427/docs/cinderx-314-optimization-study)
