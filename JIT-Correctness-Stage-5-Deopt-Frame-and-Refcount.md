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

## Deopt / live refs 测试模板

Stage 5 不重新负责 `refcount insertion`，但当改动会影响 deopt 点、helper call site、exception edge 或 live owned refs 时，必须证明运行时切回解释器后引用状态还能接住。

触发条件：

- 新增、删除或移动 deopt point / safepoint
- 改变 FrameState 里 live stack / local / cell / freevar 的对象集合
- 让 fast path 在 deopt 前持有 owned refs
- helper / fallback 可能在 incref / decref 之间抛异常
- container mutation 或 attribute store 可能在 fallback / deopt 前后改变对象所有权
- traceback、profiling、monitoring 需要观察同一帧状态

适用测试模式：

- deopt with live owned refs，证明恢复后不会 leak、double-decref 或 early-free
- may-raise helper before / after incref / decref，证明异常路径引用状态正确
- fallback 后继续解释器执行，证明 owned refs 被正确移交或释放
- container mutation during helper / fallback，证明旧值和新值的生命周期都正确
- traceback / introspection after deopt，证明 frame 值和引用状态一致
- debug build refleak-style test，用来兜底发现不平衡的 owned refs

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
- refcount-sensitive deopt / live refs tests
- `settrace` / `setprofile` / `sys.monitoring` tests

## 额外注意

Stage 5 最关键的不是“某个局部优化看起来对”，而是：

- 运行时一旦切回解释器
- frame、值、引用、监控状态还能不能完整接住

这里也是 chain-of-custody 最明显的一层：前面各阶段建立的 metadata，最后都要在这里被真实消费。
