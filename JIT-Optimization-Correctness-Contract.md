# JIT Optimization Correctness Contract

这页是给单个 JIT 优化 PR 使用的轻量 checklist。

它不是一次性写完的完整规范，而是 living document：先覆盖当前已经反复遇到的 bytecode / specialized opcode / HIR guard / deopt 风险；后续 review 新类型优化时，再把 LIR、codegen、runtime helper、refcount、free-threading 等经验回填进来。

## 怎么使用

每个优化 PR 不需要把下面所有项都写成长文，但需要能回答：

- 这次优化依赖哪些 Python 语义前提
- 哪些前提被 guard、verifier 或 helper contract 保护
- 前提失效时如何 fallback / deopt / 回到解释器语义
- 哪些正例、负例和端到端测试证明这条路径没有改坏语义

如果某一项不适用，最好显式写一句“不适用，因为……”。这比让 reviewer 猜测更安全。

## Contract Template

```text
Optimization:
Affected stages:
Python semantic source:
Fast-path assumptions:
Guards / checks that protect those assumptions:
Guard failure behavior:
May-raise points:
Side effects / memory dependencies:
FrameState / deopt requirements:
Refcount considerations:
Version-specific differences:
Required tests:
Known non-goals:
```

## Evidence Levels

### P0 - 必须有

- JIT on / off 的返回值等价
- 异常类型和异常时机等价
- fast path 正例
- guard miss / fallback 负例
- 目标函数确实被 JIT 编译
- 如果依赖 adaptive / specialized opcode，证明目标 opcode 确实被触发

### P1 - 强烈建议

- HIR shape 或 opcode count 证据
- deopt / FrameState 覆盖
- may-raise helper 的异常传播测试
- refcount-sensitive path 覆盖
- specialized opcode enabled / disabled 等价

### P2 - 按风险追加

- stress / randomized inputs
- 多线程编译
- free-threading 变体
- instrumentation / monitoring 交互
- pyperformance 或 microbenchmark 观察

P2 不是每个 PR 都要跑；当优化触到对应风险时才升级为必要证据。

## Negative Test Matrix

写负例时优先从下面挑和优化相关的维度：

- exact type -> subclass
- builtin operation -> custom dunder
- expected primitive/index type -> bool / huge int / custom `__index__`
- in-bounds -> out-of-bounds / empty container / negative boundary
- normal return -> exception path
- stable object -> mutated object
- pure-looking operation -> side-effecting operation
- monomorphic input -> changed runtime input type
- JIT on -> JIT off equivalence
- specialized opcode enabled -> disabled equivalence

负例的目的不是让 fast path 继续命中，而是证明前提不成立时不会错误套用 fast path。

## Adaptive / Specialized Opcode Notes

当 PR 消费 CPython adaptive / specialized opcode 时，contract 里至少要写清：

- base opcode 是什么
- `unspecialize()` 后是否回到正确 base opcode
- inline cache size / stack effect 是否仍按 base opcode 正确解释
- oparg 语义是否和 base opcode 一致
- CPython specialization predicate 是什么
- JIT guard 是等价、收窄、还是放宽了这个 predicate
- JIT 不支持某个 specialized opcode 时是否安全 fallback

## Worked Example: `BINARY_OP_SUBSCR_LIST_INT`

这是示例，不是完整规范。

```text
Optimization:
  Consume CPython 3.14 BINARY_OP_SUBSCR_LIST_INT and emit list/int guards.

Python semantic source:
  list.__getitem__ with Python index semantics.

CPython specialization predicate:
  exact list + exact int + non-negative compact int + in-bounds index.

JIT guard:
  exact list + exact int.

Remaining semantics:
  negative index, out-of-bounds index, and huge int must still behave like Python.
  If HIR lowers to IndexUnbox / CheckSequenceBounds / LoadArrayItem, tests must
  prove those instructions preserve Python exception and boundary behavior.

Required negative tests:
  subclass list, bool index, custom __index__, negative index, out-of-bounds,
  huge int, and mutated list contents.
```

The important review question is not just "does the specialized opcode compile?", but "which CPython predicate did the JIT keep, which predicate did it deliberately leave to later HIR/runtime checks, and where is that proven?"
