# Pyperformance + CinderX JIT Runbook

这页记录当前推荐的 `pyperformance` 验证方式。目标不是只测 benchmark worker，而是模拟交付场景：用户在已经安装 CinderX 的 Python 环境里运行 `pyperformance`，因此 pyperformance manager、venv 准备阶段和 benchmark worker 都会跑在 CinderX 下。

当前目标验证口径：

```bash
CINDERX_PLUGIN_ENABLE=1
PYTHONJITAUTO=2
AUTO_JIT=2
pyperformance --warmups 3
```

这里口语里的 `AUTOJIT=2` 在命令里落到 `PYTHONJITAUTO=2`；`AUTO_JIT=2` 只是兼容部分外层脚本的约定变量。Agent 可以根据任务额外探索其它组合，例如更低/更高阈值、`--debug-single-value`、更多 warmup 或不同 benchmark 子集，但正式结论要写清实际组合。

## 1. 默认模式：每个优化一个 opt venv

每个优化、每个候选 commit 都创建独立目录，避免远程服务器上互相污染：

```text
/root/work/cinderx-opt-runs/<opt-name>-<sha>/
  opt-venv/
  pyperf-work/
  wheelhouse/
  results/
```

这个模式里：

- `opt-venv` 安装 `pyperformance` 和当前优化的 CinderX wheel。
- 用 `opt-venv/bin/python -m pyperformance ...` 运行 pyperformance manager。
- pyperformance 创建的 worker venv 也安装同一个 CinderX wheel。
- manager 和 worker 都通过 `CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=2` 启用 CinderX/JIT。

这能同时覆盖两类风险：

- pyperformance 框架本身被 CinderX/JIT 影响，例如 manager、venv create、requirements 准备阶段。
- benchmark worker 没有真正加载待测 CinderX wheel，导致数字看起来正常但实际没测到 JIT。

## 2. 一次完整 smoke

下面是最小可复用 smoke。它验证 manager 在 CinderX 下、worker 在 CinderX 下，并跑一个 `richards` 的 `--debug-single-value`。

```bash
CPY=/path/to/python3.14
WHEELHOUSE=/path/to/cinderx-wheelhouse
RUN_ROOT=/root/work/cinderx-opt-runs/loadattr-b0c96b2
OPT_VENV="$RUN_ROOT/opt-venv"
PYPERF_WORK="$RUN_ROOT/pyperf-work"
COMMON_ENV=CINDERX_PLUGIN_ENABLE,PYTHONJITAUTO,AUTO_JIT

rm -rf "$RUN_ROOT"
mkdir -p "$RUN_ROOT" "$PYPERF_WORK" "$RUN_ROOT/results"
"$CPY" -m venv "$OPT_VENV"
OPT_PY="$OPT_VENV/bin/python"

"$OPT_PY" -m pip install pyperformance==1.13.0
"$OPT_PY" -m pip install --no-index --find-links="$WHEELHOUSE" cinderx

CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=2 AUTO_JIT=2 "$OPT_PY" - <<'PY'
import cinderx
import cinderjit

def f(x):
    return x + 1

for i in range(8):
    f(i)

print("manager_python", __import__("sys").executable)
print("manager_cinderx", cinderx.__file__)
print("manager_frame_evaluator", cinderx.is_frame_evaluator_installed())
print("manager_compile_after", cinderjit.get_compile_after_n_calls())
print("manager_toy_compiled", cinderjit.is_jit_compiled(f))
PY

cd "$PYPERF_WORK"
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=2 AUTO_JIT=2 \
  "$OPT_PY" -m pyperformance venv create \
    --inherit-environ "$COMMON_ENV" \
    -p "$OPT_PY" \
    -b richards

bench_venv=$(find "$PYPERF_WORK/venv" -mindepth 1 -maxdepth 1 -type d | head -1)
test -n "$bench_venv"
"$bench_venv/bin/python" -m pip install --no-index --find-links="$WHEELHOUSE" cinderx

CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=2 AUTO_JIT=2 "$bench_venv/bin/python" - <<'PY'
import cinderx
import cinderjit

def f(x):
    return x + 1

for i in range(8):
    f(i)

print("worker_python", __import__("sys").executable)
print("worker_cinderx", cinderx.__file__)
print("worker_frame_evaluator", cinderx.is_frame_evaluator_installed())
print("worker_compile_after", cinderjit.get_compile_after_n_calls())
print("worker_toy_compiled", cinderjit.is_jit_compiled(f))
PY

CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=2 AUTO_JIT=2 \
  "$OPT_PY" -m pyperformance run \
    --debug-single-value \
    --warmups 3 \
    --inherit-environ "$COMMON_ENV" \
    -p "$OPT_PY" \
    -b richards \
    -o "$RUN_ROOT/results/richards-smoke.json"
```

通过标准：

- manager smoke 中 `frame_evaluator True`，`compile_after 2`，toy function 已编译。
- worker smoke 中 `frame_evaluator True`，`compile_after 2`，toy function 已编译。
- `worker_cinderx` 指向本 run 的 worker venv，或明确指向本 run 专属 site-packages。
- `pyperformance run --debug-single-value --warmups 3 -b richards` 完成准备阶段和一次 worker 执行。

`--debug-single-value` 只验证 plumbing，不作为性能结果。

## 3. 目标验证命令

当前常用目标子集：

```bash
BENCHES=richards,richards_super,deltablue,go,raytrace
```

正式目标验证在 smoke 通过后运行：

```bash
cd "$PYPERF_WORK"
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=2 AUTO_JIT=2 \
  "$OPT_PY" -m pyperformance run \
    --warmups 3 \
    --inherit-environ "$COMMON_ENV" \
    -p "$OPT_PY" \
    -b "$BENCHES" \
    -o "$RUN_ROOT/results/selected-autojit2-warmup3.json"
```

如果做 A/B：

```bash
# base
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=2 AUTO_JIT=2 \
  "$BASE_OPT_PY" -m pyperformance run \
    --warmups 3 \
    --inherit-environ "$COMMON_ENV" \
    -p "$BASE_OPT_PY" \
    -b "$BENCHES" \
    -o "$BASE_RUN_ROOT/results/selected.json"

# candidate
CINDERX_PLUGIN_ENABLE=1 PYTHONJITAUTO=2 AUTO_JIT=2 \
  "$CAND_OPT_PY" -m pyperformance run \
    --warmups 3 \
    --inherit-environ "$COMMON_ENV" \
    --same-loops "$BASE_RUN_ROOT/results/selected.json" \
    -p "$CAND_OPT_PY" \
    -b "$BENCHES" \
    -o "$CAND_RUN_ROOT/results/selected.json"
```

结果说明里至少记录：

- CinderX commit / wheel 路径。
- Python 版本。
- benchmark 列表。
- `PYTHONJITAUTO`、`AUTO_JIT`、`--warmups`。
- 是否用了 `--debug-single-value`。
- manager / worker 的 CinderX probe 结果。

## 4. 并发和隔离

远程服务器多人开发时，不共享任何可变路径：

- 不共享 `opt-venv`。
- 不共享 `pyperf-work/venv`。
- 不共享 output JSON / log。
- 不共享会被 `pip install --force-reinstall` 修改的 site-packages。
- 不在正式测量时同机并发跑多组 benchmark。

可以并发做 build、wheel 准备、venv 准备或 smoke；正式性能测量最好串行，必要时用锁：

```bash
flock /tmp/cinderx-pyperf-measure.lock \
  bash run-selected.sh
```

## 5. Agent 可探索项

默认目标验证是 `PYTHONJITAUTO=2` + `--warmups 3`。Agent 可以为了定位问题自行探索：

- `PYTHONJITAUTO=8`、`10`、`20` 等阈值。
- `--warmups 1`、`3`、`11`。
- `--debug-single-value` 的快速 plumbing。
- 更小 benchmark 子集，例如只跑 `richards`。
- `PYTHONJITSPECIALIZEDOPCODES=0` 等诊断开关。

探索结果不能直接替代目标验证。最终结论要回到当前目标口径，或者明确说明为什么本次需要不同口径。

## 6. 背景知识

pyperformance 不会简单地在 `-p <python>` 指向的 venv 里直接运行所有 benchmark。它会在当前 workdir 下创建或复用自己的 worker venv，通常路径类似：

```text
./venv/cpython3.14-.../
```

所以只把 CinderX 安装进 `opt-venv` 还不够；worker venv 也必须能 import 到同一个 CinderX wheel。否则 manager 可能在 CinderX 下，但 benchmark worker 没有测到 CinderX。

CinderX wheel 的交付式自动启用路径是：

```text
site-packages/cinderx.pth
site-packages/_cinderx_auto.py
site-packages/_cinderx.so
site-packages/cinderx/
```

`cinderx.pth` 在 Python 启动时 import `_cinderx_auto`；当 `CINDERX_PLUGIN_ENABLE=1` 时，`_cinderx_auto.py` 自动导入并启用 CinderX。`PYTHONJITAUTO=N` 是当前 CinderX 自动 JIT 阈值的运行时 knob。

如果只想做性能归因，也可以另跑一组“干净 driver + CinderX worker”的模式：driver venv 不安装 CinderX，只让 worker venv 安装 CinderX。这个模式能避免 pyperformance manager 自身被 JIT 影响性能结果；但它不覆盖“框架代码被 CinderX/JIT 影响”的交付场景，因此不是本页默认模式。

`force_compile()` 只适合诊断 HIR 或确认某个函数能编译，不适合作为 pyperformance 正式结果依据。
