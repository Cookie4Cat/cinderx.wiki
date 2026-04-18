# JIT Correctness Validation Strategy

这页是 JIT 分层正确性验证的总入口。目标不是一次性证明整个 JIT 永远正确，而是把正确性拆成多层局部证明义务，再用系统级门禁把这些局部改动串起来。

## 怎么用这套页面

先区分两件事：

- `JIT Test Gate Strategy`
  - 讲的是 `PR / nightly / weekly` 要怎么跑
- 这组页面
  - 讲的是 JIT 各层改动本身，要怎么证明“这一层的变换是对的”

如果你改的是某一层的实现，先看对应阶段页面，再回到测试门禁页决定应该跑哪些门禁。

## 分层入口

- [Stage 1 - Bytecode Builder and Preload](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-1-Bytecode-Builder-Preload)
- [Stage 2 - HIR](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-2-HIR)
- [Stage 3 - LIR and Regalloc](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-3-LIR-and-Regalloc)
- [Stage 4 - Codegen and Runtime Helpers](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-4-Codegen-and-Runtime-Helpers)
- [Stage 5 - Deopt Frame and Refcount](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-5-Deopt-Frame-and-Refcount)
- [Stage 6 - End-to-End Python Semantics](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-6-End-to-End-Python-Semantics)

## 总原则

整个 JIT 的正确性拆成两类：

- 局部正确性
  - 证明某一层的变换、lowering、helper 替换本身保持语义
- 系统正确性
  - 证明这些局部改动叠起来之后，真实 Python 行为仍然正确

这组页面主要讲前者。

## 每层都要回答的 6 个问题

每次改动，无论发生在哪一层，都应该先回答：

1. 这次改动发生在哪一层？
2. 这一层要保持的语义是什么？
3. 这次改动依赖哪些前提？
4. 这次改动可能破坏哪些不变量？
5. 我加了哪些机器检查？
6. 我加了哪些正例、负例和端到端测试？

如果这 6 个问题回答不出来，通常说明改动还没有收敛到可证明的形状。

## 每层的共同落点

无论哪一层，工程上“接近证明正确”的共同要求都是：

- 变换规则足够小
- 适用前提足够明确
- 不变量足够清楚
- verifier / assert 足够硬
- 正例和负例测试足够针对
- 出问题时能快速回退

## 相关页面

- [JIT Test Gate Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Test-Gate-Strategy)
