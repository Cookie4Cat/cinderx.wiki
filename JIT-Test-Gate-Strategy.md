# JIT Test Gate Strategy

这页只定义一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，`PR / nightly / weekly` 各自跑什么，怎么把正确性和性能风险分层拦住。

它和 [JIT Correctness Validation Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Validation-Strategy) 的分工是：

- 这页讲门禁节奏和执行组合
- Validation 页面讲各阶段改动本身要证明什么

## 四个维度

- 三个测试集
  - `Lib/test`
    - 真实 CPython 语义和真实运行形态
  - `test_cinderx`
    - cinderx 自身功能、JIT 机制、专项回归
  - `RuntimeTests`
    - HIR/LIR/codegen/backend/deopt/frame 等 JIT 内核测试
- 三种运行模式
  - `no-jit`
  - `jit-all`
  - `adaptive-aware`
- 两种构建模式
  - `release/opt`
  - `debug/dbg`
- 三种测量模式
  - `normal`
  - `telemetry`
  - `perf`

## 关系

- 运行模式主要作用在 `Lib/test`
  - `Lib/test` 是验证 `CPython 3.14.3 (GIL build)` 自适应解释器、specialization 和 JIT 联动的主场
- 构建模式主要作用在 `RuntimeTests` 和 `test_cinderx`
  - `debug` 用来尽早炸 `assert / verifier`
  - `release` 用来验证真实交付行为
- `telemetry` 只给启用了 JIT 的正确性任务
  - 第一阶段至少看两类信息：
    - 实际编译了多少函数、哪些函数被编译
    - deopt 的数量和原因
- `perf` 单独给性能任务
  - 不和 telemetry 混跑

## adaptive-aware 必须真正打开 specialization 链

`adaptive-aware` 不只是换个 runner。它必须把 CPython 3.14 自适应链路真正打开、并跑到特化态，否则这条 lane 会假绿：opcode 还没被 quicken，JIT 根本没消费 specialized / attr-cache 路径，attr-cache 相关 bug 整条看不见。

`Lib/test` 的 `adaptive-aware` lane 至少要保证：

- specialized opcodes 和 attr caches 同时开启（`PYTHONJITSPECIALIZEDOPCODES=1` + `PYTHONJITATTRCACHES=1`）；只开一个或都不开，都可能让 attr-cache 相关 bug 整条消失
- compile-after 阈值设成能让用例在测试时长内真正跨过特化 + 编译门槛（例如 `--adaptive-compile-after 24`），而不是高到从不特化
- 配合 worker / dispatcher 隔离、单 worker 跑，让 quicken 状态稳定复现
- 用 telemetry 验证目标 specialized opcode / 编译确实发生，而不是只看测试绿

典型反面案例：`test.test_zipimport` 的 LOAD_ATTR_SLOT header-offset bug 只在 “dispatcher + frame-eval-adaptive-aware + compile-after=24 + specialized opcodes + attr caches” 同时满足时才稳定复现；普通 `unittest`、以及单独关掉 specialized opcodes 或 attr caches，都会通过。完整分析见 [Correctness Contract Case 2](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract)。

## PR

PR 是主正确性门禁。

- `Lib/test`
  - `release + no-jit + normal`
  - `release + jit-all + telemetry`
  - `release + adaptive-aware + telemetry`
- `test_cinderx`
  - `release + normal`
  - `debug + normal`
  - 需要特殊 JIT 行为的用例，由测试自身控制
- `RuntimeTests`
  - `release + normal`
  - `debug + normal`
  - `DT覆盖率：增量80%  全量70%`
- 核心性能回归
  - `release + perf`

PR 的目标是：

- 守住 `Lib/test` 的三条主执行链
- 守住 `RuntimeTests` 在 `debug` 下的 assert / verifier
- 守住 `test_cinderx` 的专项机制回归
- 守住明显性能倒退

## Nightly

Nightly 专门补 PR 没覆盖到、但高价值的风险。

- `Lib/test`
  - `ASAN + jit-all + telemetry`
  - `ASAN + adaptive-aware + telemetry`
  - 只跑高价值子集
- `test_cinderx`
  - `ASAN + telemetry`
- `RuntimeTests`
  - `ASAN + normal`
- 多线程编译专项
  - 保持并扩展 `cinderx/TestScripts/test_multithreaded_compile.sh`
- repeat / stress
  - 对 nightly 稳定性套件做 `2-3` 轮
- 更完整的性能回归
  - `release + perf`

Nightly 重点抓：

- UAF / 越界 / 低频 crash
- 多线程编译和长生命周期状态问题
- JIT coverage 假象
- 更完整的性能回退

## Weekly

Weekly 先收缩，只做当前最现实的增强项。

- 代表性稳定性套件长跑
  - `release + jit-all + telemetry`
  - `release + adaptive-aware + telemetry`
  - `debug + normal`
- 长跑性能趋势
  - `release + perf`
- `UBSAN`
  - 后续实现
- `TSAN`
  - 后续实现

## 隔离和执行规则

`Lib/test` 默认必须带：

- worker / process isolation
- respawn
- replay

不要把单个长生命周期进程直跑整套 `Lib/test` 当默认门禁。

这里默认延续并扩展现有设施，而不是从零新建：

- `cinderx/TestScripts/test_multithreaded_compile.sh`
- `cinderx/TestScripts/jitlist_bisect.py`

## Telemetry 口径

第一阶段 telemetry 只做 coverage / health 证据，不直接做性能门禁。

默认至少看：

- 实际编译函数数
- 被编译函数名
- deopt 数量
- deopt 原因

它主要防两类假象：

- 测试绿了，但几乎没走到 JIT
- JIT 触发了，但大量路径靠 deopt / fallback 扛过去

## 每个优化的最低要求

进入这套门禁前，每个优化至少要补：

- 正例测试
- 负例测试
- verifier / assert

如果是跨层优化，例如 inliner，还要额外说明：

- 这一层建立的前提，下一层怎么继续保持
- deopt / frame / metadata 的 chain-of-custody 是否完整

## 相关页面

- [JIT Correctness Validation Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Validation-Strategy)
- [Cross-Layer - Chain of Custody](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Chain-of-Custody)
- [Cross-Layer - Inliner Correctness](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Inliner)
- [Stage 1 - Bytecode Builder and Preload](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-1-Bytecode-Builder-Preload)
- [Stage 2 - HIR](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-2-HIR)
- [Stage 3 - LIR and Regalloc](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-3-LIR-and-Regalloc)
- [Stage 4 - Codegen and Runtime Helpers](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-4-Codegen-and-Runtime-Helpers)
- [Stage 5 - Deopt Frame and Runtime Reference Consistency](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-5-Deopt-Frame-and-Refcount)
- [Stage 6 - End-to-End Python Semantics](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-6-End-to-End-Python-Semantics)
