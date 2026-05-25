# JIT Correctness Stage 5 - Deopt, Frame, and Runtime Reference Consistency

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，deopt、frame 恢复和运行时引用一致性要怎么证明“JIT 在运行时状态切换里没有把语义改坏”。

## 这一层要证明什么

- deopt 恢复出的 locals / stack / cell / freevar 正确
- bytecode resume offset 正确
- traceback / frame 链正确
- deopt 时 live-reg 和对象引用关系一致
- GC-visible roots 和 frame map 正确
- tracing / profiling / monitoring 打开后状态机正确

## 这一层不再主讲什么

`refcount insertion` 本身已经归到 Stage 2。

这一层只保留运行时那一半：

- deopt 时 live-reg / 引用一致性
- 运行时 frame / traceback / instrumentation 状态是否仍正确

## 这一层最容易出的错

- deopt 恢复值错
- resume 位置错
- traceback / frame 链错
- live-reg 和引用状态不一致
- tracing / profiling / monitoring 打开后状态错

## 工程上的证明策略

- 所有可 deopt 点都必须有明确 frame state
- deopt 要证明三件事：
  - 恢复位置对
  - 恢复值对
  - 恢复后解释器能继续正确执行
- 对 tracing / profile / monitoring，要明确：
  - 什么时候禁用 JIT
  - 什么时候 deopt
  - 什么时候允许重新进入 JIT

这里也预留后续细化：

- PEP 669 / `sys.monitoring`

## 机器检查

- frame / deopt metadata 检查
- live-reg / 引用一致性检查
- instrumentation state assert
- generator / coroutine suspend-resume 一致性检查

## 最低测试

- deopt tests
- frame tests
- traceback / introspection tests
- generator / coroutine deopt tests
- `settrace` / `setprofile` / `sys.monitoring` tests

## 额外注意

Stage 5 最关键的不是“某个局部优化看起来对”，而是：

- 运行时一旦切回解释器
- frame、值、引用、监控状态还能不能完整接住

这里也是 chain-of-custody 最明显的一层：前面各阶段建立的 metadata，最后都要在这里被真实消费。
