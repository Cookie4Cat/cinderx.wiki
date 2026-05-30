# JIT Correctness Validation Strategy

这组页面只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，JIT 各阶段改动本身要怎么证明“这一层没有把语义改坏”。

除非页面明确标注为历史实验环境，后续 Test Gate、Stage、Cross-Layer contract 都以这个版本组合为策略基线；`CPython 3.14.4` 等历史实测记录只作为实验结果引用，不作为正确性策略基线。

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

## 跨层硬问题：may-raise 与 exception table

如果 lowering 引入、删除、移动或替换 `may-raise` 点，除了证明异常类型和异常时机等价，还必须回答：

- 当前 bytecode offset 是否位于 `co_exceptiontable` 的 protected range 内？
- 原始异常是否应该由当前 frame 的 `try` / `except` / `finally` / `with` handler 捕获？
- 新 helper、fast path 或 fallback 抛出的异常是否仍然沿着原 bytecode 的 same-frame exception edge 传播？
- 如果无法证明 exception edge 等价，是否在 protected region 内保守回退到 generic lowering？

这里的核心不是“fallback 调用了通用 Python API 就一定保守”，而是 helper fallback 抛出的异常必须继续被原本应该捕获它的 frame handler 捕获。

典型失败模式：

```python
def caught_flip(perm, k):
    try:
        perm[: k + 1] = perm[k::-1]
    except ValueError:
        return "caught"
    return perm
```

如果 JIT 把 `perm[: k + 1] = perm[k::-1]` 折叠成一个 helper，例如 `CallStatic + CheckNeg`，helper 抛出的 `ValueError` 不能只在异常类型上等价；它还必须继承原 `STORE_SLICE` 所在 bytecode offset / FrameState / exception table 语义。否则解释器会在当前 frame 的 `except ValueError` 中返回 `"caught"`，JIT 却可能让异常直接逃出函数。

这类优化的测试不能只断言“异常抛出来了”。至少还要证明：

- fast path 确实命中，而不是退回 generic lowering
- helper / fallback 抛出的异常类型和时机与解释器一致
- 同一 may-raise 操作放在当前函数帧的 `try` / `except` protected region 内时，异常仍被 same-frame handler 捕获
- 如果无法证明上述 exception edge 等价，protected region 内必须禁用该 folding 或回退 generic lowering

## PR 级 Living Checklist

除了按阶段回答上面的 6 个问题，每个优化 PR 还应该填写一份轻量 correctness contract。

这份 checklist 是 living document：先覆盖当前已经反复遇到的 bytecode / specialized opcode / HIR guard / deopt 风险；后续 review 新类型优化时，再把 LIR、codegen、runtime helper、refcount 等经验回填进去。

入口：[JIT Optimization Correctness Contract](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract)

## RuntimeTests 硬性要求

所有 JIT 优化 PR 只要触碰 bytecode builder、preload、HIR、LIR、codegen、runtime helper、deopt/frame state，或者消费 CPython adaptive / specialized opcode，都必须新增或扩展 `RuntimeTests` 覆盖对应内核级契约。

`test_cinderx`、端到端 Python 测试、pyperformance 或 microbenchmark 不能替代 `RuntimeTests`。它们只能作为系统语义和性能证据的补充；局部 lowering / pass / codegen 契约必须在 `RuntimeTests` 中有机器检查。

最低要求：

- fast path 正例：证明目标路径确实命中，例如目标 specialized opcode、HIR shape、LIR shape、helper 调用或 codegen 形态出现
- fallback / guard miss 负例：证明前提不成立时不会错误套用 fast path
- 如果依赖 adaptive / specialized opcode：测试必须先触发目标 opcode，再验证 JIT 消费后的形态或行为
- 如果改动涉及 deopt、FrameState、borrowed / owned ref、may-raise helper 或 side effect 顺序：必须补对应 RuntimeTests 断言

只有纯文档、注释、测试工具或完全不改变 JIT 行为的重构可以不新增 RuntimeTests；这种例外必须在 PR 说明里显式写清楚。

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

## 跨层议题

以下议题是现实里必须考虑的，但不在当前阶段页里展开到细节：

- inliner 跨层正确性
  - 它同时依赖 preload、HIR、deopt、frame state
- chain-of-custody
  - 某一层建立的语义前提，下一层如何继续保持并验证

这两个方法论类议题先单独占位：

- [Cross-Layer - Chain of Custody](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Chain-of-Custody)
- [Cross-Layer - Inliner Correctness](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Inliner)

## 相关页面

- [JIT Test Gate Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Test-Gate-Strategy)
- [JIT Optimization Correctness Contract](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract)
- [Cross-Layer - Chain of Custody](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Chain-of-Custody)
- [Cross-Layer - Inliner Correctness](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Inliner)
