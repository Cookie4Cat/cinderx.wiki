# Pyperformance + CinderX JIT 跑法

这页记录如何用 `pyperformance` 评估 CinderX JIT 优化。核心原则是：先确认 benchmark 的调用形态，再选择 JIT 阈值和 warmup；最后必须用 probe / HIR 证明热点函数确实进入了 CinderX JIT。

## 0. 这页能解决什么

这页是跑法 runbook，不是完整环境搭建文档。只看这页，应该足够回答下面这些问题：

- 某个 pyperformance benchmark 应该用默认 JIT 阈值，还是低阈值。
- `compile_after` 和 `warmups` 应该怎么配。
- 如何判断一次结果是不是真的触发了 CinderX JIT。
- 什么时候可以把结果写进优化结论。

但从零复现实验还需要已有的本地 benchmark 框架，包括：

- 能构建 base/head 两份 CinderX。
- 能在 Docker / ARM 环境里运行同一套 Python 和 pyperformance。
- 有负责注入 `sitecustomize.py` 的 runner，例如 `perf/scripts/run-cinderx-pyperformance.py` 或 `perf/scripts/run-cinderx-pyperformance-suppress.py`。
- runner 已经把 `PYTHONPATH`、`PYTHONNOUSERSITE`、`LD_LIBRARY_PATH` 和 `CINDERX_COMPILE_AFTER` 传进 pyperf worker。

如果这些脚本不存在，先不要直接手写 `pyperformance run` 得出结论；应该先补 runner 和 probe，否则很容易跑出“看起来正常、实际没有加载 `_cinderx.so`”的结果。

## 1. 先把 benchmark 分成两类

### A. 调用次数少 / 内部循环很重

典型例子：`nbody`、`raytrace`、`fannkuch`、`spectral_norm`、`scimark`、`float`、`nqueens`。

`nbody` 的热点在 `advance(dt, iterations)`。默认参数下，`advance()` 一次调用内部跑 `iterations=20000`，但 CinderX 的自动 JIT 是按 Python 函数调用次数触发，不看函数内部 loop 次数。

`nbody` 是最明显的例子，但不是唯一需要特殊处理的例子。凡是热点函数调用次数少、单次调用内部做大量循环或数值计算的 benchmark，都不能直接用默认 `cinderx.jit.auto()` 的 `compile_after=1000` 来判断 JIT 性能。否则热点函数可能在测量窗口里一直没有被编译，结果接近“没开 JIT”。

推荐跑法：

```bash
--compile-after 10 --warmups 11
```

这里的 `10/11` 是有意选择：

- `compile_after_n_calls(10)` 的语义是前 10 次调用解释执行。
- 第 11 次调用才进入 JIT 编译路径。
- 所以 `pyperformance --warmups 11` 能把编译触发放进 warmup 阶段，避免第一个 measured value 承担编译成本。

如果只用：

```bash
--compile-after 10 --warmups 10
```

对于每个 pyperf value 只调用一次的函数，编译可能落到第一个 measured value 里，结果会混入编译成本。

### B. Python 函数 / 方法调用本身很多

典型例子：`richards`、`richards_super`。

`richards` 的 workload 是调度器和一组 task object 之间反复调用方法，例如：

- `Task.runTask`
- `Task.qpkt`
- `Task.release`
- `Task.isTaskHoldingOrWaiting`
- `IdleTask.fn`
- `WorkTask.fn`
- `HandlerTask.fn`
- `DeviceTask.fn`

这类 benchmark 本身会产生大量 Python 函数 / 方法调用，默认 `compile_after=1000` 有机会自然触发热点函数编译。除非明确在测试“低阈值策略”，否则不应该为了它直接把阈值降到 10 后再宣称这是默认 JIT 性能。

推荐跑法：

```bash
--compile-after 1000
```

或者使用 `cinderx.jit.auto()` 的默认策略，但为了实验可复现，建议显式记录阈值为 `1000`。

这类 benchmark 的重点不是把 warmup 和阈值做成 `1000/1001`，而是用 probe 证明默认阈值下热点函数是否已经自然 compiled。因为一次 pyperf value 内部通常已经包含大量方法调用。

## 2. 不要只看 pyperformance 数字

正式判断一轮结果之前，至少要确认这几件事：

1. `sitecustomize.py` 只在 pyperf benchmark worker 中激活 CinderX JIT。
2. worker 继承了 `PYTHONPATH`，能加载待测 CinderX 的 `cinderx/PythonLib` 和源码目录。
3. worker 继承了 `LD_LIBRARY_PATH`，否则 `_cinderx.so` 可能因为找不到新版本 `libstdc++` 而加载失败。
4. `cinderx.jit.get_compile_after_n_calls()` 是预期阈值。
5. `cinderx.is_frame_evaluator_installed()` 为 `True`。
6. 热点函数出现在 `cinderx.jit.get_compiled_functions()` 里。

这次 `nbody` 调试里遇到的真实问题是：`sitecustomize.py` 执行了，但 pyperf 子 worker 没继承 `LD_LIBRARY_PATH`，导致 `_cinderx.so` 加载失败。表面上 benchmark 正常跑完，实际 compiled functions 是 0，所以数字不能用。

## 3. 推荐的 worker 注入方式

runner 里生成临时 `sitecustomize.py`，并通过 `--inherit-environ` 把必要环境传给 pyperf worker：

```bash
PYTHONPATH=<instrument_site>:<cinderx>/cinderx/PythonLib:<cinderx>
PYTHONNOUSERSITE=1
CINDERX_COMPILE_AFTER=10
LD_LIBRARY_PATH=<toolchain-libs>:...
```

pyperformance 命令需要继承：

```bash
--inherit-environ PYTHONPATH,PYTHONNOUSERSITE,LD_LIBRARY_PATH,CINDERX_COMPILE_AFTER
```

如果要记录 probe，再额外继承：

```bash
CINDERX_SUPPRESS_PROBE_OUT
CINDERX_SUPPRESS_FUNCS
```

`sitecustomize.py` 应该只在 pyperf worker 中激活，而不是在 manager、venv 创建、pip install 阶段激活。判断条件可以基于：

- `sys.argv` 中有 `run_benchmark.py` 或 `/benchmarks/bm_`
- 同时有 `--worker` 或 `--worker-*`

## 4. 低调用 / 长循环 benchmark 的固定验证模板

推荐命令形态：

```bash
python perf/scripts/run-cinderx-pyperformance-suppress.py \
  --benchmarks nbody,raytrace,fannkuch,spectral_norm,scimark,float,nqueens \
  --mode rigorous \
  --compile-after 10 \
  --warmups 11 \
  --cinderx-src /work/cinderx-pr70-head \
  --output /path/to/head-nbody.json \
  --log /path/to/head-nbody.log \
  --probe /path/to/head-nbody-probe.json
```

probe 里应该能看到：

- `compile_after == 10`
- `frame_evaluator == true`
- `_cinderx` 指向待测源码对应的 `_cinderx.so`
- `compiled` 列表里有对应 benchmark 的热点函数。以 `nbody` 为例，应该包含：
  - `advance`
  - `report_energy`
  - `offset_momentum`
  - `bench_nbody`

对其它同类 benchmark，也要用同样方法确认热点函数自然 compiled，例如：

- `raytrace`: vector / point / scene 相关热点方法
- `fannkuch`: `fannkuch`
- `spectral_norm`: 主计算函数和 inner loop helper
- `scimark`: `Random.nextDouble`、`Random.initialize` 以及对应 kernel 函数
- `float`: 数值循环热点
- `nqueens`: 搜索 / board state 相关热点

HIR 还要单独确认 specialized opcode 真的被 CinderX lowering 了。以 `BINARY_OP_SUBSCR_LIST_INT` 为例，应该看：

- adaptive bytecode 里有 `BINARY_OP_SUBSCR_LIST_INT`
- base HIR 仍残留 generic `BinaryOp`
- patch 后 HIR 的 `BinaryOp` 消失或减少
- patch 后 `LoadArrayItem` / 对应 fast path opcode 增加

这能证明收益来自目标优化，而不是测量噪声或错误触发。

## 5. `richards` / `richards_super` 的固定验证模板

推荐命令形态：

```bash
python perf/scripts/run-cinderx-pyperformance-suppress.py \
  --benchmarks richards,richards_super \
  --mode rigorous \
  --compile-after 1000 \
  --cinderx-src /work/cinderx-head \
  --output /path/to/head-richards.json \
  --log /path/to/head-richards.log \
  --probe /path/to/head-richards-probe.json
```

这里不建议默认改成 `--compile-after 10`。原因是 `richards` 本身就是调用密集型 benchmark，默认阈值下应该能自然触发热点方法编译。正确问题是：

- 默认阈值下热点方法是否 compiled？
- compiled 方法里是否包含 task dispatch / attr / method 相关热点？
- HIR 是否吃到了这轮优化要接的 specialized opcode？
- deopt 是否因为 guard 策略不合理而异常增多？

如果默认阈值下热点没有 compiled，再考虑单独记录一组低阈值实验，但要把它标成“低阈值策略实验”，不要和默认 JIT 策略混在一起。

## 6. 结果解读标准

一条 pyperformance 结果可以作为优化证据，至少要满足：

- base/head 使用同一容器、同一 Python、同一 pyperformance、同一 mode。
- base/head 使用同一 JIT 阈值和 warmup 策略。
- probe 证明两边都实际启用了 CinderX JIT。
- 目标热点函数已经自然 compiled，不依赖 `force_compile()`。
- HIR / runtime stats 能解释收益来源。
- 如果是 `fast` 模式观察到收益，最好再补 `rigorous` 或多轮结果。

`force_compile()` 只适合作为诊断工具，例如确认某个 opcode lowering 后 HIR 长什么样。正式性能结论不应该依赖 `force_compile()`，因为它绕开了运行时调用计数和类型信息收集过程。

## 7. 快速决策表

| benchmark 类型 | 例子 | 推荐阈值 | 推荐 warmup | 判断重点 |
| --- | --- | ---: | ---: | --- |
| 调用次数少 / 内部循环重 | `nbody`, `raytrace`, `fannkuch`, `spectral_norm`, `scimark`, `float`, `nqueens` | `10` | `11` | 热点函数是否在测量前自然 compiled |
| 调用 / 方法分发密集 | `richards`, `richards_super` | `1000` | pyperformance 默认或固定实验值 | 默认策略是否自然 compiled |
| focused HIR 诊断 | 自写小函数 / 单 benchmark 函数 | 可低阈值或临时 force compile | 不作为正式跑分 | 只看 HIR 形态 |

## 8. 推荐结论写法

对于低调用 / 长循环 benchmark：

> `nbody`、`raytrace`、`fannkuch`、`spectral_norm`、`scimark`、`float`、`nqueens` 这类 benchmark 可能存在热点函数调用次数少、单次调用内部循环很重的问题。由于 CinderX JIT 按函数调用次数触发，默认 `compile_after=1000` 可能不足以评估这些用例的 JIT 优化。正式跑分使用 `compile_after=10` 和 `pyperformance --warmups=11`，并通过 probe 确认目标热点函数在 worker 中自然 compiled，通过 HIR 确认目标 specialized opcode 被 lowering。

对于 `richards`：

> `richards` 是 Python 方法调用密集型 benchmark。正式跑分优先使用默认阈值 `compile_after=1000`，通过 probe 确认热点 task/method dispatch 已自然 compiled。只有在研究低阈值策略时，才额外记录 `compile_after=10` 结果，并与默认策略结果分开解释。
