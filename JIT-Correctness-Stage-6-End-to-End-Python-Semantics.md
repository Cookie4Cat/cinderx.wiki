# JIT Correctness Stage 6 - End-to-End Python Semantics

这一层要证明的是：从 Python 用户视角看，JIT 打开以后程序行为仍和解释器一致。

## 这一层要保持什么

- 返回值一致
- 异常类型和时机一致
- Python 对象行为一致
- adaptive 路径和 jit-all 路径行为一致
- 长跑下不 crash
- 跨测试不污染

## 这层最容易出的错

- 正常路径对，边角协议错
- 冷路径对，adaptive 路径错
- 测试绿了，但没真正走到 JIT
- 长生命周期状态泄漏
- 低概率 crash / deopt storm / fallback 掏空覆盖

## 工程上的证明策略

- 用三类主体测试集：
  - `Lib/test`
  - `test_cinderx`
  - `RuntimeTests`
- 用关键运行模式：
  - `no-jit`
  - `jit-all`
  - `adaptive-aware`
- 用关键构建模式：
  - `release`
  - `debug`
- 用 telemetry 防覆盖假象：
  - 编译函数数
  - deopt 信息
- 用 isolation / respawn / stress 防状态污染和低概率问题

## 机器检查

- 测试结果本身
- telemetry 证明真正走到 JIT
- isolation / respawn 正常
- 核心性能没有明显倒退

## 最低测试

- `PR / nightly / weekly` 门禁体系
- 核心性能回归
- repeat / stress
- 后续 sanitizer
