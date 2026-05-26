# Pyperformance + CinderX JIT 跑法

这页记录如何用 `pyperformance` 评估 CinderX JIT 优化。核心原则是：先用干净的 pyperformance driver 创建 benchmark worker venv，再把待测 CinderX 配进 worker venv 的 site-packages；之后选择 JIT 阈值和 warmup，并用 probe / HIR 证明热点函数确实进入了 CinderX JIT。

## 0. 这页能解决什么

这页是跑法 runbook，不是完整环境搭建文档。只看这页，应该足够回答下面这些问题：

- 某个 pyperformance benchmark 应该用默认 JIT 阈值，还是低阈值。
- `compile_after` 和 `warmups` 应该怎么配。
- 如何判断一次结果是不是真的触发了 CinderX JIT。
- 什么时候可以把结果写进优化结论。

从零复现实验还需要已有的本地 benchmark 环境，包括：

- 能构建 base/head 两份 CinderX。
- 能在 Docker / ARM 环境里运行同一套 Python 和 pyperformance。
- 有一个不安装 CinderX wheel 的干净 pyperformance driver venv。
- 每个 base/head 各自有独立 pyperformance workdir 和 worker venv。
- 待测 CinderX wheel 已经安装进对应 worker venv，或按 README 方式让 worker venv 能看到已安装 CinderX 的 site-packages。

不要直接用装了 CinderX 的 Python 执行 `CINDERX_PLUGIN_ENABLE=1 python -m pyperformance run ...` 得出结论；那会让 pyperformance manager / venv 创建 / requirements 准备阶段也被 CinderX/JIT 影响。正确边界是：driver 尽量干净，CinderX 只作为 benchmark worker 的 site-packages 和继承环境出现。

## 1. 先把 benchmark 分成两类

### A. 调用次数少 / 内部循环很重

典型例子：`nbody`、`raytrace`、`fannkuch`、`spectral_norm`、`scimark`、`float`、`nqueens`。

`nbody` 的热点在 `advance(dt, iterations)`。默认参数下，`advance()` 一次调用内部跑 `iterations=20000`，但 CinderX 的自动 JIT 是按 Python 函数调用次数触发，不看函数内部 loop 次数。

`nbody` 是最明显的例子，但不是唯一需要特殊处理的例子。凡是热点函数调用次数少、单次调用内部做大量循环或数值计算的 benchmark，都不能直接用默认 `cinderx.jit.auto()` 的 `compile_after=1000` 来判断 JIT 性能。否则热点函数可能在测量窗口里一直没有被编译，结果接近“没开 JIT”。

推荐跑法：

```bash
PYTHONJITAUTO=10
pyperformance run --warmups 11
```

这里的 `10/11` 是有意选择：

- `compile_after_n_calls(10)` 的语义是前 10 次调用解释执行。
- 第 11 次调用才进入 JIT 编译路径。
- 所以 `pyperformance --warmups 11` 能把编译触发放进 warmup 阶段，避免第一个 measured value 承担编译成本。

如果只用：

```bash
PYTHONJITAUTO=10
pyperformance run --warmups 10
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
PYTHONJITAUTO=1000
```

或者使用 `cinderx.jit.auto()` 的默认策略，但为了实验可复现，建议显式记录阈值为 `1000`。

这类 benchmark 的重点不是把 warmup 和阈值做成 `1000/1001`，而是用 probe 证明默认阈值下热点函数是否已经自然 compiled。因为一次 pyperf value 内部通常已经包含大量方法调用。

## 2. 不要只看 pyperformance 数字

正式判断一轮结果之前，至少要确认这几件事：

1. pyperformance driver venv 没有安装待测 CinderX wheel。
2. pyperformance worker venv 里能 import 到待测 CinderX wheel。
3. worker 继承了 `CINDERX_PLUGIN_ENABLE` 和 `PYTHONJITAUTO`。
4. `cinderx.jit.get_compile_after_n_calls()` 是预期阈值。
5. `cinderx.is_frame_evaluator_installed()` 为 `True`。
6. 热点函数出现在 `cinderx.jit.get_compiled_functions()` 里。

这类问题最容易产生“数字看起来正常，但实际没测到 CinderX”的假象。只要 worker venv 没有正确加载 `_cinderx.so`，或者 `compile_after` 不是预期值，这轮结果就不能作为 CinderX JIT 性能证据。

## 3. 推荐的 worker venv 准备方式

推荐把 pyperformance driver 和 benchmark worker 分开理解：

- driver：只安装 `pyperformance`，不安装待测 CinderX wheel。
- worker：由 `pyperformance venv create` 创建，负责真实执行 benchmark，需要能从 site-packages 加载待测 CinderX。

一个最小流程：

```bash
DRIVER=/path/to/clean-driver-venv/bin/python
TARGET=/path/to/cpython-or-target-venv/bin/python
WHEELHOUSE=/path/to/cinderx-wheelhouse
WORK=/path/to/pyperf-work
BENCHES=richards,richards_super,deltablue,go,raytrace

mkdir -p "$WORK"
cd "$WORK"

"$DRIVER" -m pip install pyperformance==1.13.0
"$DRIVER" -m pyperformance venv create \
  --inherit-environ http_proxy,https_proxy \
  -p "$TARGET" \
  -b "$BENCHES"

bench_venv=$(find "$WORK/venv" -mindepth 1 -maxdepth 1 -type d | head -1)
test -n "$bench_venv"
```

然后配置 worker 的 site-packages。更稳妥的方式是直接把待测 wheel 装进 worker venv：

```bash
"$bench_venv/bin/python" -m pip install \
  --no-index --find-links="$WHEELHOUSE" \
  --force-reinstall cinderx
```

如果当前环境已经按 README 把 CinderX 安装到了 target/system site-packages，也可以在 `venv create` 后修改 worker 的 `pyvenv.cfg`：

```bash
sed -i 's/^include-system-site-packages = false/include-system-site-packages = true/' \
  "$bench_venv/pyvenv.cfg"
```

两种方式选一种即可；base/head 对比时更推荐 per-worker 安装 wheel，避免系统 site-packages 变成共享可变状态。

先直接用 worker venv 验证 CinderX/JIT 激活：

```bash
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=8 AUTO_JIT=8 \
  "$bench_venv/bin/python" - <<'PY'
import cinderx
import cinderjit

print("cinderx", cinderx.__file__)
print("frame_evaluator", cinderx.is_frame_evaluator_installed())
print("compile_after", cinderjit.get_compile_after_n_calls())
PY
```

期望看到 `frame_evaluator True` 和预期的 `compile_after`。`AUTO_JIT` 只是兼容部分外层脚本的约定变量，CinderX 运行时真正读取的是 `PYTHONJITAUTO`。

运行时让 worker 继承 CinderX 开关：

```bash
COMMON_ENV=CINDERX_PLUGIN_ENABLE,PYTHONJITAUTO,AUTO_JIT

cd "$WORK"
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=8 AUTO_JIT=8 \
  "$DRIVER" -m pyperformance run \
    --inherit-environ "$COMMON_ENV" \
    --warmups 3 \
    -p "$TARGET" \
    -b "$BENCHES" \
    -o "$WORK/result.json"
```

这里即使 shell 环境里有 `CINDERX_PLUGIN_ENABLE=1`，driver 也不会自动启用 CinderX，因为 driver venv 没有安装 CinderX wheel；真正加载 CinderX 的是 worker venv。

### 交付场景 rehearsal：manager 和 worker 都跑在 CinderX 下

如果目标是验证“用户在已经安装 CinderX 的 Python 环境里运行 pyperformance 或其它工具”这种交付场景，可以给每个优化创建一个独立 `opt-venv`，里面同时安装 `pyperformance` 和该优化对应的 CinderX wheel。这样 pyperformance manager、venv 准备阶段和 benchmark worker 都会在 CinderX 开启的环境下运行，可以捕获框架代码被 JIT 后暴露出来的正确性问题。

目录建议：

```text
/root/work/cinderx-opt-runs/<opt-name>-<sha>/
  opt-venv/
  pyperf-work/
  wheelhouse/
  results/
```

最小 smoke：

```bash
CPY=/path/to/python3.14
WHEELHOUSE=/path/to/cinderx-wheelhouse
RUN_ROOT=/root/work/cinderx-opt-runs/loadattr-b0c96b2
OPT_VENV="$RUN_ROOT/opt-venv"
PYPERF_WORK="$RUN_ROOT/pyperf-work"
COMMON_ENV=CINDERX_PLUGIN_ENABLE,PYTHONJITAUTO,AUTO_JIT

mkdir -p "$RUN_ROOT" "$PYPERF_WORK" "$RUN_ROOT/results"
"$CPY" -m venv "$OPT_VENV"
OPT_PY="$OPT_VENV/bin/python"

"$OPT_PY" -m pip install pyperformance==1.13.0
"$OPT_PY" -m pip install --no-index --find-links="$WHEELHOUSE" cinderx

CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=8 AUTO_JIT=8 "$OPT_PY" - <<'PY'
import cinderx
import cinderjit

def f(x):
    return x + 1

for i in range(32):
    f(i)

print("manager_cinderx", cinderx.__file__)
print("manager_frame_evaluator", cinderx.is_frame_evaluator_installed())
print("manager_compile_after", cinderjit.get_compile_after_n_calls())
print("manager_toy_compiled", cinderjit.is_jit_compiled(f))
PY

cd "$PYPERF_WORK"
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=8 AUTO_JIT=8 \
  "$OPT_PY" -m pyperformance venv create \
    --inherit-environ "$COMMON_ENV" \
    -p "$OPT_PY" \
    -b richards

bench_venv=$(find "$PYPERF_WORK/venv" -mindepth 1 -maxdepth 1 -type d | head -1)
"$bench_venv/bin/python" -m pip install --no-index --find-links="$WHEELHOUSE" cinderx

CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=8 AUTO_JIT=8 "$bench_venv/bin/python" - <<'PY'
import cinderx
import cinderjit
print("worker_cinderx", cinderx.__file__)
print("worker_frame_evaluator", cinderx.is_frame_evaluator_installed())
print("worker_compile_after", cinderjit.get_compile_after_n_calls())
PY

CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=8 AUTO_JIT=8 \
  "$OPT_PY" -m pyperformance run \
    --debug-single-value \
    --warmups 1 \
    --inherit-environ "$COMMON_ENV" \
    -p "$OPT_PY" \
    -b richards \
    -o "$RUN_ROOT/results/richards-smoke.json"
```

这个 smoke 的通过标准是：

- manager smoke 中 `frame_evaluator True`，`compile_after` 等于预期值。
- worker smoke 中 `frame_evaluator True`，并且 `cinderx.__file__` 位于该 run 的 worker venv 或本 run 专属 site-packages。
- `pyperformance run --debug-single-value -b richards` 能完成准备阶段和一次 benchmark worker 执行。

这条 rehearsal 路径更像 correctness / release smoke，不是唯一的性能跑法。正式性能归因仍然建议另跑一组干净 driver + CinderX worker 的 A/B，以避免 pyperformance manager 自身被 JIT 后影响性能结论。

### 并发和隔离规则

这种跑法有明确的文件级并发风险：不要让两个 pyperformance 任务共享同一个 workdir、同一个 `./venv`、同一个 worker venv、同一个输出 JSON 或同一个待修改的 site-packages。`venv create`、`pip install --force-reinstall`、修改 `pyvenv.cfg` 和 `pyperformance run` 如果并发操作同一棵 worker venv，会出现 wheel 串用、venv 被覆盖、配置被改掉或结果文件互相覆盖。

安全做法是：

- base/head 使用不同 workdir，例如 `base-pyperf/` 和 `cand-pyperf/`。
- 每个并发任务都有自己的 `venv/`、output JSON、log 和 wheelhouse。
- 如果使用 `include-system-site-packages = true`，不要在跑分期间更新全局 CinderX 安装。
- 正式性能测量不要在同一台机器上并发跑多组 benchmark；即使文件隔离正确，CPU/IO/cache 竞争也会污染结果。并发只适合做 build、venv 准备或 `--debug-single-value` plumbing smoke。

## 4. 低调用 / 长循环 benchmark 的固定验证模板

推荐命令形态：

```bash
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=10 AUTO_JIT=10 \
  "$DRIVER" -m pyperformance run \
    --inherit-environ CINDERX_PLUGIN_ENABLE,PYTHONJITAUTO,AUTO_JIT \
    --warmups 11 \
    -p "$TARGET" \
    -b nbody,raytrace,fannkuch,spectral_norm,scimark,float,nqueens \
    -o /path/to/head-nbody.json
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
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=1000 AUTO_JIT=1000 \
  "$DRIVER" -m pyperformance run \
    --inherit-environ CINDERX_PLUGIN_ENABLE,PYTHONJITAUTO,AUTO_JIT \
    --warmups 3 \
    -p "$TARGET" \
    -b richards,richards_super \
    -o /path/to/head-richards.json
```

这里不建议默认改成 `PYTHONJITAUTO=10`。原因是 `richards` 本身就是调用密集型 benchmark，默认阈值下应该能自然触发热点方法编译。正确问题是：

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

> `nbody`、`raytrace`、`fannkuch`、`spectral_norm`、`scimark`、`float`、`nqueens` 这类 benchmark 可能存在热点函数调用次数少、单次调用内部循环很重的问题。由于 CinderX JIT 按函数调用次数触发，默认 `PYTHONJITAUTO=1000` 可能不足以评估这些用例的 JIT 优化。正式跑分使用 `PYTHONJITAUTO=10` 和 `pyperformance --warmups=11`，并通过 probe 确认目标热点函数在 worker 中自然 compiled，通过 HIR 确认目标 specialized opcode 被 lowering。

对于 `richards`：

> `richards` 是 Python 方法调用密集型 benchmark。正式跑分优先使用默认阈值 `compile_after=1000`，通过 probe 确认热点 task/method dispatch 已自然 compiled。只有在研究低阈值策略时，才额外记录 `compile_after=10` 结果，并与默认策略结果分开解释。
