# JIT Correctness Validation Strategy

这组页面只讨论一个范围：`ARM + CPython 3.14 + cinderx` 下，JIT 各阶段改动本身要怎么证明“这一层没有把语义改坏”。

它和 [JIT Test Gate Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Test-Gate-Strategy) 的分工是：

- `JIT Test Gate Strategy`
  - 讲 `PR / nightly / weekly` 怎么跑
- 这组页面
  - 讲 bytecode、HIR、LIR、codegen、deopt、端到端语义这些阶段各自要证明什么

## 分层入口

- [Stage 1 - Bytecode Builder and Preload](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-1-Bytecode-Builder-Preload)
- [Stage 2 - HIR](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-2-HIR)
- [Stage 3 - LIR and Regalloc](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-3-LIR-and-Regalloc)
- [Stage 4 - Codegen and Runtime Helpers](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-4-Codegen-and-Runtime-Helpers)
- [Stage 5 - Deopt Frame and Runtime Reference Consistency](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-5-Deopt-Frame-and-Refcount)
- [Stage 6 - End-to-End Python Semantics](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-6-End-to-End-Python-Semantics)

## 基本原则

JIT 的工程正确性不直接证明“整个系统永远正确”，而是拆成两类：

- 局部正确性
  - 某一层的变换、lowering、helper 替换本身保持语义
- 系统正确性
  - 这些局部改动叠起来后，真实 Python 行为仍然正确

这组页面讲前者；后者交给 gate 页面。

## 每层都要回答的 6 个问题

1. 这次改动发生在哪一层？
2. 这一层要保持的语义是什么？
3. 这次改动依赖哪些前提？
4. 这次改动可能破坏哪些不变量？
5. 我加了哪些机器检查？
6. 我加了哪些正例、负例和端到端测试？

如果这 6 个问题说不清，通常说明改动还没有收敛到可证明的形状。

## PR 级 Living Checklist

除了按阶段回答上面的 6 个问题，每个优化 PR 还应该填写一份轻量 correctness contract。

这份 checklist 是 living document：先覆盖当前已经反复遇到的 bytecode / specialized opcode / HIR guard / deopt 风险；后续 review 新类型优化时，再把 LIR、codegen、runtime helper、refcount、free-threading 等经验回填进去。

入口：[JIT Optimization Correctness Contract](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract)

## 统一要求

无论哪一层，工程上接近“证明正确”的最低要求都是：

- 规则足够小
- 前提足够明确
- 不变量足够清楚
- verifier / assert 足够硬
- 正例和负例测试足够针对
- 出问题时能快速回退

## 现有设施

这套策略不是从零开始建，默认依赖并扩展现有仓库设施：

- HIR 文本 fixture
  - `cinderx/RuntimeTests/hir_tests`
- HIR 预期更新脚本
  - `cinderx/TestScripts/update_hir_expected.py`
- HIR SSA verifier
  - `cinderx/Jit/hir/ssa.cpp`
- HIR stats
  - `cinderx/Jit/hir/hir_stats.cpp`
- jitlist 缩小工具
  - `cinderx/TestScripts/jitlist_bisect.py`
- 多线程编译专项
  - `cinderx/TestScripts/test_multithreaded_compile.sh`

## 跨层议题

以下议题是现实里必须考虑的，但不在当前阶段页里展开到细节：

- inliner 跨层正确性
  - 它同时依赖 preload、HIR、deopt、frame state
- chain-of-custody
  - 某一层建立的语义前提，下一层如何继续保持并验证
- PEP 669 / `sys.monitoring`
  - 主要落在 Stage 5 和 Stage 6，后续再细化

这两个方法论类议题先单独占位：

- [Cross-Layer - Chain of Custody](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Chain-of-Custody)
- [Cross-Layer - Inliner Correctness](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Inliner)

## 相关页面

- [JIT Test Gate Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Test-Gate-Strategy)
- [JIT Optimization Correctness Contract](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract)
- [Cross-Layer - Chain of Custody](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Chain-of-Custody)
- [Cross-Layer - Inliner Correctness](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Inliner)
