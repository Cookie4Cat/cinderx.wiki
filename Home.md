# CinderX Optimization Notes

这个 wiki 主要记录两类内容：

- 开发分支以及它们对应解决的问题
- 针对 `CPython 3.14 + CinderX JIT` 的定点优化思路、实现方式和验证结果

## 分支说明

### [codex/runtime-tests-cmake](https://github.com/Cookie4Cat/cinderx/tree/codex/runtime-tests-cmake)
补通 `GCC 14.2 + CMake` 环境下的 `RuntimeTests` 构建和运行链路，主要用于后续 JIT / HIR / runtime helper 的 focused correctness 验证。

### [codex/attr-instance-value-fast-path](https://github.com/Cookie4Cat/cinderx/tree/codex/attr-instance-value-fast-path)
对应优化记录：[利用 CPython 3.14 的 `LOAD_ATTR_INSTANCE_VALUE` / `STORE_ATTR_INSTANCE_VALUE`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-LOAD_ATTR_INSTANCE_VALUE)

把 `CPython 3.14` 已经识别出的实例字段访问 specialization 真正接进 CinderX，降低 `richards`、`deltablue` 等对象字段访问密集 workload 的通用 attribute runtime 成本。

### [codex/load-attr-method-with-values](https://github.com/Cookie4Cat/cinderx/tree/codex/load-attr-method-with-values)
对应优化记录：[利用 CPython 3.14 的 `LOAD_ATTR_METHOD_WITH_VALUES`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-LOAD_ATTR_METHOD_WITH_VALUES)

把 `CPython 3.14` 的稳定实例方法加载特化真正接进 CinderX，减少 `richards`、`deltablue` 里重复出现的通用 method lookup / attr glue 成本。

### [codex/rebind-aware-load-global-guard](https://github.com/Cookie4Cat/cinderx/tree/codex/rebind-aware-load-global-guard)
对应优化记录：[对会重绑定的模块全局使用 exact-type guard](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Rebound-Global-Guards)

针对会被模块函数反复 `STORE_GLOBAL` 重绑定的 heap-object 全局，从 `GuardIs` 改成 `GuardType(exact)`，主要解决 `deltablue` 里 `planner` 的 `LOAD_GLOBAL` deopt。

### [codex/binary-op-subtract-int-fast-path](https://github.com/Cookie4Cat/cinderx/tree/codex/binary-op-subtract-int-fast-path)
对应优化记录：[让 `BINARY_OP_SUBTRACT_INT` 在混合数值场景下继续留在 JIT 中执行](https://github.com/Cookie4Cat/cinderx/wiki/JIT-BINARY_OP_SUBTRACT_INT)

针对 `raytrace` 里 `Point.__sub__` 这种混合 `int/float` 减法热点，把 `BINARY_OP_SUBTRACT_INT` 从“硬 guard + deopt”改成更窄的 subtract helper fast path。

### [codex/meteor-contest-fastpaths](https://github.com/Cookie4Cat/cinderx/tree/codex/meteor-contest-fastpaths)
对应优化记录：[优化 `meteor_contest` 的容器 fast path](https://github.com/Cookie4Cat/cinderx/wiki/JIT-METEOR_CONTEST)

围绕 `meteor_contest:solve()` 里的热点容器操作，接住 `list[:]` full-copy specialization、exact `list[int]` / `list[idx] = value` fast path，并把一元 `min(set/frozenset)` 改写成更窄的 runtime helper。

## JIT 优化记录

### [利用 CPython 3.14 的 `LOAD_ATTR_INSTANCE_VALUE` / `STORE_ATTR_INSTANCE_VALUE`](JIT-LOAD_ATTR_INSTANCE_VALUE)
`CPython 3.14` 已经会把一部分热点实例属性访问特化成 `LOAD_ATTR_INSTANCE_VALUE` 和 `STORE_ATTR_INSTANCE_VALUE`，但之前 `CinderX` 在字节码进入 HIR 前把这类 specialization 抹平了，导致 JIT 仍然走通用 attribute runtime 路径。这个改动把这两类 specialized opcode 保留下来，在 HIR lowering 时改写成专门的 runtime helper，并复用 3.14 inline cache 里已有的 `type_version` 和 `offset` 信息。

### [利用 CPython 3.14 的 `LOAD_ATTR_METHOD_WITH_VALUES`](JIT-LOAD_ATTR_METHOD_WITH_VALUES)
把 `CPython 3.14` 已经识别出的稳定实例方法加载特化真正接进 CinderX，减少 `richards`、`deltablue` 里反复出现的通用 method lookup / attr glue 成本。

### [对会重绑定的模块全局使用 exact-type guard](JIT-Rebound-Global-Guards)
对象 `deltablue` 里 `planner` 这类会反复重绑定的新实例全局，不再死守对象 identity，而是改成 `GuardType(exact)`，避免无意义的 `LOAD_GLOBAL` deopt。

### [让 `BINARY_OP_SUBTRACT_INT` 在混合数值场景下继续留在 JIT 中执行](JIT-BINARY_OP_SUBTRACT_INT)
针对 `raytrace` 里 `Point.__sub__` 这种热点，把“硬 guard + deopt”改成更窄的 subtract helper fast path，尽量把常见 `int/float` 混合减法留在 JIT 中完成。

### [优化 `meteor_contest` 的容器 fast path](JIT-METEOR_CONTEST)
围绕 `meteor_contest:solve()` 里的热点容器操作，接住 `list[:]` full-copy specialization、exact `list[int]` / `list[idx] = value` fast path，并把一元 `min(set/frozenset)` 改写成更窄的 runtime helper。

## 建议的阅读顺序

1. 先看 `LOAD_ATTR_INSTANCE_VALUE / STORE_ATTR_INSTANCE_VALUE`
2. 再看 `LOAD_ATTR_METHOD_WITH_VALUES`
3. 然后看 `LOAD_GLOBAL` guard 策略
4. 再看 `meteor_contest` 的容器 fast path
5. 最后看数值型 benchmark 的 subtract fast path
