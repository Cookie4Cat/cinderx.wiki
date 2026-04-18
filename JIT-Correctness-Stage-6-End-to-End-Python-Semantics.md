# JIT Correctness Stage 6 - End-to-End Python Semantics

这页只讨论一个范围：`ARM + CPython 3.14 + cinderx` 下，端到端要拿什么当 oracle，证明“JIT 打开以后，从 Python 用户视角看程序行为仍然等价”。

## 这一层的 oracle

Stage 6 不再讲 `PR / nightly / weekly` 怎么排班；那是 gate 页的工作。

这一层只定义端到端 oracle：

- `JIT` 和 `no-JIT` 的可观察行为必须等价

这里的可观察行为至少包括：

- 返回值
- 异常类型
- 异常时机
- Python 侧副作用
- `sys.monitoring` / tracing / profiling 事件

## 这一层最容易出的错

- 正常路径对了，但异常时机变了
- 冷路径对了，adaptive 路径错了
- JIT 触发了，但大量行为靠 deopt / fallback 扛过去
- 长生命周期运行后出现跨测试污染或低概率 crash

## 工程上的证明策略

- 用 `Lib/test` 做真实 CPython 语义主集
- 用 `test_cinderx` 补 cinderx 机制级专项
- 用 `RuntimeTests` 补内核级反例和不变量测试
- 用 telemetry 证明端到端测试真的走到了 JIT，而不是只在解释器里绿了
- 用 isolation / respawn / repeat 处理长生命周期污染和低概率问题

## 机器检查

- 测试结果本身
- telemetry 证明 JIT 真的被触发
- deopt 信息没有异常膨胀
- isolation / respawn 机制本身稳定

## 最低测试

- `Lib/test`
- `test_cinderx`
- `RuntimeTests`
- 关键运行模式下的 JIT / no-JIT 对照
- `sys.monitoring` 相关行为测试

## 额外注意

Stage 6 不是在证明“所有内部状态都一样”，而是在证明：

- 从 Python 可观察角度看
- JIT 和 no-JIT 给出的行为一样

这也是 gate 页最终要守住的目标，但 gate 页只负责节奏，不重复定义这个 oracle。
