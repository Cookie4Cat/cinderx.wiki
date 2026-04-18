# JIT Correctness Stage 5 - Deopt Frame and Refcount

这一层要证明的是：JIT 在 deopt、异常、frame introspection、GC、析构重入等情况下，程序状态仍然正确。

## 这一层要保持什么

- deopt 恢复出的 locals / stack / cell / freevar 正确
- bytecode resume offset 正确
- traceback / frame 链正确
- refcount 时序正确
- GC-visible roots 和 frame map 正确
- instrumentation / tracing 激活后的状态机正确

## 这层最容易出的错

- deopt 恢复值错
- resume 位置错
- traceback/frame 链错
- 提前或滞后 decref
- destructor / re-entrancy 时序错
- tracing / profiling 打开后状态错

## 工程上的证明策略

- 所有可 deopt 点都必须有明确 frame state
- deopt 要证明：
  - 恢复位置对
  - 恢复值对
  - 恢复后解释器可继续执行
- refcount insertion 当 correctness pass 看，不当普通优化
- tracing/profile/monitoring 明确：
  - 禁用 JIT
  - deopt
  - reopt
  的状态机

## 机器检查

- frame/deopt metadata verifier
- refcount/live-reg 一致性检查
- instrumentation state assert
- generator/coroutine suspend-resume 一致性检查

## 最低测试

- deopt tests
- frame tests
- refcount tests
- traceback/introspection tests
- generator/coroutine deopt tests
- settrace/setprofile/sys.monitoring tests
