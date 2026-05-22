# JIT Test Gate Strategy

这页记录当前已经实现的 `ARM64 + Linux + CPython 3.14 + cinderx` 本地测试门禁，以及还没有落地但仍然需要保留的正确性、测量和性能目标。

它和 [JIT Correctness Validation Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Validation-Strategy) 的分工是：

- 这页讲门禁入口、执行组合和当前覆盖范围
- Validation 页面讲各阶段改动本身要证明什么

## 当前实现状态

当前实现是仓库内的本地 gate，不是 GitHub Actions 的线上 PR gate。

- 本地入口：`ci_pipeline/run_gate.py`
- Suite 配置：`ci_pipeline/suites/*.toml`
- Python 兼容性矩阵：`ci_pipeline/python_compat_matrix.toml`
- 中英文说明：`ci_pipeline/README.md` 和 `ci_pipeline/README_CN.md`
- 产物目录：`build/testgate/<suite>-<timestamp>-<pid>/`
- 每个 job 会输出 log，suite 会输出 `summary.json`
- suite 目标环境默认要求 `python = 3.14`、`arch = arm64`、`system = Linux`

当前 `.github/workflows/ci.yml` 仍是通用 wheel/test matrix：

- `ubuntu-latest`、`ubuntu-24.04-arm`、`windows-latest`
- CPython `3.14.0` 到 `3.14.4`
- 构建 wheel、安装 wheel、运行一部分 `test_cinderx`
- 没有接入 `ci_pipeline/run_gate.py`
- 没有运行 RuntimeTests 覆盖率门禁、daily compat fan-out、Lib/test adaptive-aware gate

## 当前 Pipeline

### PR 本地门禁

命令：

```bash
python3.14 ci_pipeline/run_gate.py pr --coverage
```

当前 `pr` pipeline 顺序是：

- `runtime`
  - 运行 native `RuntimeTests`
  - 通过 CMake 构建 `runtime_tests`
  - `--coverage` 时开启 native C/C++ 覆盖率
  - 覆盖率后处理失败或低于阈值时，pipeline 停在进入 `cinderx_local` 之前
- `cinderx_local`
  - 构建本地 release wheel
  - 安装到独立 venv
  - 运行 `test_cinderx_release`

当前 PR 本地门禁没有实现：

- `Lib/test` 的 PR 级全量三模式矩阵
- `no-jit`
- `jit-all`
- debug/dbg 构建模式
- telemetry 采集和阈值
- 性能回归门禁
- GitHub Actions PR 自动执行

### Daily 本地门禁

命令：

```bash
CINDERX_TEST_WHEEL=/path/to/cinderx.whl \
python3.14 ci_pipeline/run_gate.py daily
```

当前 `daily` pipeline 顺序是：

- `runtime`
- `cinderx_local`
  - 自动设置 `CINDERX_LOCAL_RUN_LIBTEST=1`
  - 除 `test_cinderx_release` 外，还运行本地 wheel 的 Lib/test adaptive-aware jobs
- `wheel_compat_<name>`
  - 来自 `ci_pipeline/python_compat_matrix.toml` 的 `supported` entries
  - 当前包括 `cp3140`、`cp3141`、`cp3142`、`cp3143`
- `wheel_compat_negative_<name>`
  - 来自同一矩阵的 `unsupported` entries
  - 当前包括 `cp3144`、`cp3116`

Daily 不负责构建外部 compat wheel，调用方必须通过 `CINDERX_TEST_WHEEL` 传入。每个 compat entry 会生成独立子目录、venv、logs 和 `summary.json`，顶层 summary 会把每个 Python 版本作为独立 job 展示。

当前 daily 没有实现：

- ASAN/UBSAN/TSAN
- repeat/stress 多轮稳定性长跑
- telemetry
- 性能趋势或性能回归判断
- 自动 nightly 调度

## 当前 Suite 覆盖

### RuntimeTests

`ci_pipeline/suites/runtime.toml` 当前只有一个 job：

- `runtime_tests`
  - `kind = "runtime_tests"`
  - 默认 CMake build type 是 `RelWithDebInfo`
  - 默认启用 `ENABLE_XXCLASSLOADER=1`
  - 默认使用 `{repo}/../cinderx-local-deps` 作为 FetchContent 依赖缓存
  - `--coverage` 时启用 `ENABLE_COVERAGE=ON`

覆盖率阈值当前定义在 `ci_pipeline/run_gate.py` 的 `COVERAGE_MIN_PERCENT`：

- line：`50.0%`
- function：`60.0%`
- branch：`30.0%`

覆盖率后处理使用：

- `gcov`
- `lcov`
- `genhtml`

LCOV 输出会过滤第三方依赖、测试代码、构建目录和临时目录。这个阈值当前按 runtime-only 覆盖范围校准。

### test_cinderx

`ci_pipeline/suites/cinderx_local.toml` 当前包含：

- `setup_release`
  - 构建本地 release wheel
  - 设置 `CINDERX_INCLUDE_TEST_PACKAGE_DATA=1`
  - 安装到独立 venv
- `test_cinderx_release`
  - 调用 `cinderx/TestScripts/TestScriptsKunpeng/test_cinderx_runner.py`
  - 运行当前 Kunpeng runner 定义的 `test_cinderx` suites

`test_cinderx_runner.py` 当前会覆盖：

- 顶层 `test_cinderx/test*.py`
- `test_kunpeng/test*.py`
- `test___static__`
- `test_compiler`，但排除 `test_sbs_stdlib.py` 和 `test_compiler/test_strict`
- `test_cpython_overrides`
- `test_cinderjit`
- `test_coro_extensions`
- `test_jit_coroutines`
- `test_jit_attr_cache`
- `test_parallel_gc`
- `test_perf_profiler_precompile`
- `test_type_cache`
- `test_jit_support_instrumentation` 的 ARM64 支持子集
- `test_frame_evaluator_clean_slate`

已知排除和债务：

- `test_jit_support_instrumentation.py` 只跑 ARM64 当前支持的用例
- `test_compiler_sbs_stdlib_0.py` 到 `test_compiler_sbs_stdlib_9.py` 仍作为 Kunpeng `test_cinderx` 债务，不纳入主门禁
- `test_compiler/test_sbs_stdlib.py` 和 `test_compiler/test_strict` 当前不在主 runner 覆盖里

### Lib/test

当前 Lib/test 只在 `daily` pipeline 中通过 `CINDERX_LOCAL_RUN_LIBTEST=1` 启用，不在 `pr` pipeline 默认启用。

当前本地 wheel 的 Lib/test jobs：

- `lib_test_adaptive_aware_24`
  - `--mode frame-eval-adaptive-aware`
  - `--adaptive-compile-after 24`
  - `--runner dispatcher`
  - `--num-workers auto`
  - `--worker-timeout 1200`
  - `--worker-respawn-interval 10`
- `lib_test_official_skip_ok_26`
  - 同样使用 `frame-eval-adaptive-aware`
  - `--adaptive-compile-after 24`
  - `--runner dispatcher`
  - `--worker-respawn-interval 1`
  - 使用 `cinderx/TestScripts/TestScriptsKunpeng/lib_test_daily_official_skip_ok_26.txt`
  - 使用 `--include-skipped-modules`

`lib_test_runner.py` 当前只暴露 `frame-eval-adaptive-aware` 这一种 gate mode。它会写入 `sitecustomize.py` startup hook，要求：

- CinderX 初始化成功
- frame evaluator 安装成功
- JIT enabled
- adaptive compile threshold 设置为指定值
- worker 进程写入 startup marker

执行隔离当前由 dispatcher/regrtest worker、worker timeout、worker respawn interval 和独立 temp 目录提供。

当前 Lib/test 没有实现：

- `no-jit` gate mode
- `jit-all` gate mode
- PR 级 Lib/test 默认门禁
- telemetry 采集
- replay 自动化

### Wheel Compat

`wheel_compat` 用外部 wheel 和指定 Python 版本运行兼容性验证：

- 需要 `CINDERX_TEST_WHEEL`
- 需要 `CINDERX_TEST_PYTHON`
- 安装外部 wheel 到独立 venv
- 运行选定的 `test_cinderx` suites
- 运行两个 Lib/test adaptive-aware jobs

`wheel_compat_negative` 验证不支持的 Python 版本会失败：

- 需要 `CINDERX_TEST_WHEEL`
- 需要 `CINDERX_UNSUPPORTED_TEST_PYTHON`
- 调用 `ci_pipeline/wheel_compat_negative.py`

## 当前测量

当前已经实现的测量：

- job 级 log
- suite 级 `summary.json`
- pytest/test runner 的 passed/failed/error/skipped/deselected 计数解析
- RuntimeTests native 覆盖率
- LCOV HTML 报告
- coverage threshold 失败报告

当前没有实现但保留为目标：

- JIT telemetry
- 实际编译函数数
- 被编译函数名
- deopt 数量
- deopt 原因
- JIT coverage/health 阈值
- 性能测量和性能回归阈值

Telemetry 第一阶段仍然应该只做 coverage / health 证据，不直接做性能门禁。它主要防两类假象：

- 测试绿了，但几乎没走到 JIT
- JIT 触发了，但大量路径靠 deopt / fallback 扛过去

## 未实现的进一步正确性保证

这些内容还没有落地到当前 gate，但仍然保留为后续目标。

### PR 级目标

- `Lib/test`
  - `release + no-jit + normal`
  - `release + jit-all + telemetry`
  - `release + adaptive-aware + telemetry`
- `test_cinderx`
  - `release + normal`
  - `debug + normal`
  - 特殊 JIT 行为由测试自身控制
- `RuntimeTests`
  - `release + normal`
  - `debug + normal`
  - 覆盖率目标需要重新按当前 native coverage 口径校准
- 核心性能回归
  - `release + perf`

### Nightly 级目标

- `Lib/test`
  - `ASAN + jit-all + telemetry`
  - `ASAN + adaptive-aware + telemetry`
  - 高价值子集
- `test_cinderx`
  - `ASAN + telemetry`
- `RuntimeTests`
  - `ASAN + normal`
- 多线程编译专项
  - 保持并扩展 `cinderx/TestScripts/test_multithreaded_compile.sh`
- repeat / stress
  - 对稳定性套件做 `2-3` 轮
- 更完整的性能回归
  - `release + perf`

Nightly 目标是补 PR 没覆盖到、但高价值的风险：

- UAF / 越界 / 低频 crash
- 多线程编译和长生命周期状态问题
- JIT coverage 假象
- 更完整的性能回退

### Weekly 级目标

- 代表性稳定性套件长跑
  - `release + jit-all + telemetry`
  - `release + adaptive-aware + telemetry`
  - `debug + normal`
- 长跑性能趋势
  - `release + perf`
- `UBSAN`
- `TSAN`

## 未实现的性能测试

性能 gate 当前没有接入。

后续仍应单独维护 `perf` 任务，并且不要和 telemetry 混跑。候选范围包括：

- 核心 micro benchmark
- pyperformance/CinderX JIT runbook 中定义的代表性任务
- 长跑性能趋势
- 明显性能倒退阈值

性能结果应该和正确性结果分开判断：正确性 gate 负责拦功能和语义风险，性能 gate 负责拦吞吐、延迟、编译时间、内存或退化趋势。

## 每个优化的最低要求

进入这套门禁前，每个优化至少要补：

- 正例测试
- 负例测试
- verifier / assert

如果是跨层优化，例如 inliner，还要额外说明：

- 这一层建立的前提，下一层怎么继续保持
- deopt / frame / metadata 的 chain-of-custody 是否完整

## 相关页面

- [JIT Correctness Validation Strategy](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Validation-Strategy)
- [Cross-Layer - Chain of Custody](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Chain-of-Custody)
- [Cross-Layer - Inliner Correctness](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Cross-Layer-Inliner)
- [Stage 1 - Bytecode Builder and Preload](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-1-Bytecode-Builder-Preload)
- [Stage 2 - HIR](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-2-HIR)
- [Stage 3 - LIR and Regalloc](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-3-LIR-and-Regalloc)
- [Stage 4 - Codegen and Runtime Helpers](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-4-Codegen-and-Runtime-Helpers)
- [Stage 5 - Deopt Frame and Runtime Reference Consistency](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-5-Deopt-Frame-and-Refcount)
- [Stage 6 - End-to-End Python Semantics](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-6-End-to-End-Python-Semantics)
