# JIT Test Gate Strategy

这页给出一份面向 `ARM + CPython 3.14 + cinderx` 的可执行测试门禁方案。目标不是用形式化方法证明 JIT 永远正确，而是在工程上尽量把正确性风险压到最低，并让性能回归可见、可控。

## 基本关系

先固定四个维度：

- 三个测试集
  - `Lib/test`：真实 CPython 语义和真实运行形态
  - `test_cinderx`：cinderx 自身功能、JIT 机制、专项回归
  - `RuntimeTests`：HIR/LIR/codegen/backend/deopt/frame/refcount/verifier
- 三种运行模式
  - `no-jit`：基线
  - `jit-all`：冷路径，首次调用尽快编译
  - `adaptive-aware`：先让解释器热身/自适应，再进入 JIT
- 两种构建模式
  - `release/opt`：真实交付行为和性能
  - `debug/dbg`：assert、verifier、内部不变量
- 三种测量模式
  - `normal`：正常跑测试
  - `telemetry`：采 JIT 覆盖和健康信息
  - `perf`：专门测性能，不混入会扰动性能的 telemetry

四者之间的关系是：

- `Lib/test` 重点区分运行模式，因为它最适合验证 `CPython 3.14` 的真实执行路径，尤其是 adaptive interpreter 和 JIT 的联动。
- `RuntimeTests` 重点区分构建模式，因为它最适合在 `debug` 下尽早炸出 assert/verifier 问题。
- `test_cinderx` 介于两者之间，重点是功能覆盖和专项机制验证；特定 JIT 行为通常由测试自身控制，不需要机械地把整套测试按三种运行模式三倍展开。
- 只要任务实际启用了 JIT，就默认开 `telemetry`；性能任务单独走 `perf`，不要和 telemetry 混跑。

## PR

PR 是主正确性门禁，默认较重：

- `Lib/test`
  - `release + no-jit + normal`
  - `release + jit-all + telemetry`
  - `release + adaptive-aware + telemetry`
- `test_cinderx`
  - `release + normal`
  - `debug + normal`
- `RuntimeTests`
  - `release + normal`
  - `debug + normal`
- 核心性能回归
  - `release + perf`
  - 只放一小组高信号 benchmark / workload，主要拦明显性能倒退

PR 的策略是：

- 用 `Lib/test` 守住 `no-jit / jit-all / adaptive-aware` 三条主执行链
- 用 `RuntimeTests` 守住 JIT 内核和 `debug` 下的 assert/verifier
- 用 `test_cinderx` 守住 cinderx 自身功能和专项机制
- 用核心性能回归守住明显性能倒退

## Nightly

Nightly 不再重复 PR 的全部组合，只补 PR 覆盖不到、但高价值的风险：

- `Lib/test`
  - `ASAN + jit-all + telemetry`
  - `ASAN + adaptive-aware + telemetry`
  - 跑高价值子集，不追求全集
- `test_cinderx`
  - `ASAN + telemetry`
- `RuntimeTests`
  - `ASAN + normal`
- 多线程编译专项
  - `release + jit-all + telemetry`
- repeat / stress
  - 对 nightly 稳定性套件做 `2-3` 轮
- 更完整的性能回归
  - `release + perf`

Nightly 的职责是：

- 抓 UAF / 越界 / 低频 crash
- 抓多线程编译和长生命周期状态问题
- 用 telemetry 防“测试绿了但几乎没走到 JIT”
- 补更完整的性能回归

## Weekly

Weekly 先收缩，只做当前最现实的增强项：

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

Weekly 现阶段的职责主要是：

- 用更高强度 repeat / stress 放大低概率稳定性问题
- 观察性能趋势和抖动
- 为后续接入 `UBSAN / TSAN` 预留节奏

## 隔离与执行规则

`Lib/test` 默认必须走 worker / process isolation，配合 respawn 和 replay。不要把“单个长生命周期进程直跑整套”当默认门禁方式。

`TestScripts` 主要承担编排职责：

- isolation
- respawn
- replay
- multithreaded compile
- stress orchestration

这层主要防：

- 跨测试污染
- 长生命周期状态泄漏
- 不隔离就 crash 的问题

## Telemetry 的执行口径

当前先把 telemetry 收敛到两类最有价值的信息：

- JIT 实际编译了多少函数、哪些函数被编译
- deopt 的数量和原因

第一阶段不要把 telemetry 直接做成硬失败门禁，而是先把它当成 coverage / health 证据：

- 防“测试全绿但几乎没触发 JIT”
- 防“JIT 触发了，但大量路径靠 deopt / fallback 扛过去”

等数据稳定后，再考虑把少量稳定指标升级成 hard gate。

## 每个优化的附加要求

每个优化在进入这套门禁前，至少要满足：

- 有正例测试
- 有负例测试，证明前提不满足时不会误触发
- 有 verifier / assert，尽量让错误在 pass/backend 结束时立刻炸

## 一句话执行版

PR 用 `Lib/test + test_cinderx + RuntimeTests` 守住主正确性，其中 `Lib/test` 跑 `no-jit / jit-all / adaptive-aware`，`RuntimeTests` 和 `test_cinderx` 覆盖 `release / debug`；nightly 专门补 `ASAN + 多线程编译 + repeat/stress + 更完整性能回归`；weekly 先做长跑稳定性和性能趋势，`UBSAN / TSAN` 后续实现。

## Related Pages

- [JIT Correctness Validation Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Validation-Strategy)
- [Stage 1 - Bytecode Builder and Preload](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-1-Bytecode-Builder-Preload)
- [Stage 2 - HIR](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-2-HIR)
- [Stage 3 - LIR and Regalloc](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-3-LIR-and-Regalloc)
- [Stage 4 - Codegen and Runtime Helpers](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-4-Codegen-and-Runtime-Helpers)
- [Stage 5 - Deopt Frame and Refcount](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-5-Deopt-Frame-and-Refcount)
- [Stage 6 - End-to-End Python Semantics](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-6-End-to-End-Python-Semantics)
