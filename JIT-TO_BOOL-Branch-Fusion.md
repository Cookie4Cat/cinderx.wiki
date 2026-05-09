# JIT TO_BOOL 分支融合优化

这页记录从 PR72 `TO_BOOL_BOOL` false-positive 复盘之后，重新实现的安全 `TO_BOOL` 优化候选。

最终分支：

- [`guo/to-bool-branch-fusion`](https://github.com/Cookie4Cat/cinderx/tree/guo/to-bool-branch-fusion)

## 背景

PR72 里的 `go` 接近 2x 加速已经确认是错误优化：`TO_BOOL_BOOL` lowering 没有保住 exact-bool 语义，导致 truthy 非 bool 对象被误判成 false，搜索路径被剪掉。

这个结论记录在：

- [TO_BOOL_BOOL 错误优化反面案例](https://github.com/Cookie4Cat/cinderx/wiki/JIT-TO_BOOL_BOOL-False-Positive)

因此新的目标不是复现 `go` 奇迹，而是安全消费 CPython 3.14 的 `TO_BOOL_*` adaptive 信息，在语义不变的前提下拿到可见 macro 收益。

## 最终保留的优化

最终补丁保留这些 specialized opcode：

- `TO_BOOL_BOOL`
- `TO_BOOL_INT`
- `TO_BOOL_LIST`
- `TO_BOOL_STR`

明确不保留：

- `TO_BOOL_NONE`
- `TO_BOOL_ALWAYS_TRUE`

其中 `TO_BOOL_ALWAYS_TRUE` 曾作为实验候选，但没有完整 CPython inline-cache type-version guard 时风险较高，并且拆分测试没有证明它值得进入主补丁，所以最终摘除。

## 核心实现

### 1. `TO_BOOL_* + POP_JUMP_IF_*` 融合

HIR builder 识别连续字节码形态：

```text
TO_BOOL_*
POP_JUMP_IF_TRUE / POP_JUMP_IF_FALSE
```

命中特化类型时，直接产生条件分支，不再生成中间 Python bool object。

miss path 不 deopt，而是回到 generic `IsTruthy`，保证 warmed type 和运行时 type 不一致时仍保持 Python truthiness 语义。

### 2. `TO_BOOL_BOOL` 指针 fast path

`TO_BOOL_BOOL` 不再使用会错误剪枝的裸 singleton compare。最终 fast path 是：

- `x == Py_True` -> true
- `x == Py_False` -> false
- 其他对象 -> generic `IsTruthy`

这样可以同时吃到 bool hit path，又不把 `1`、`[1]`、`object()` 这类 truthy 非 bool 对象误判成 false。

### 3. `TO_BOOL_INT/LIST/STR` 窄 truthiness

命中 exact type 时直接读取底层字段：

| opcode | fast path |
| --- | --- |
| `TO_BOOL_INT` | exact `int`，检查 long sign/zero tag |
| `TO_BOOL_LIST` | exact `list`，读取 `ob_size` |
| `TO_BOOL_STR` | exact `str`，读取 unicode length |

不匹配时走 generic `IsTruthy`。

### 4. `PrimitiveBoxBool` 分支 fast path

非融合场景里，如果条件值来自 `PrimitiveBoxBool(CBool)`，`emitJumpIf` / `emitPopJumpIf` 直接对底层 `CBool` 发 `CondBranch`，避免：

```text
PrimitiveBoxBool -> LoadConst(Py_True) -> PrimitiveCompare -> CondBranch
```

### 5. HIR / LIR 后处理

为了让分支融合真正落到更短机器码，补了两层 cleanup：

- HIR `BoolPhi + CondBranch` 分支复制：把 fast/slow path join 后的 bool phi 分支复制回 predecessor，减少最终 bool materialization。
- LIR flags-only producer：当 `Compare` / `IntToBool` 的输出只被紧邻 branch 消费时，删除多余 `setcc/cset`，直接用 flags 分支。
- type-check hit fallthrough layout：让 `CondBranchCheckType` 的命中路径更容易成为 fallthrough。

## 测试覆盖

PythonLib 测试补在：

- [`cinderx/PythonLib/test_cinderx/test_jit_specialization.py`](https://github.com/Cookie4Cat/cinderx/blob/guo/to-bool-branch-fusion/cinderx/PythonLib/test_cinderx/test_jit_specialization.py)

覆盖重点：

- specialized opcode 是否保留
- hit path 语义
- miss path 语义
- `TO_BOOL_NONE` 不要求保留，只测 generic correctness
- `TO_BOOL_ALWAYS_TRUE` 不进入主优化，只保留 generic correctness

关键 miss cases：

| opcode | miss cases |
| --- | --- |
| `TO_BOOL_BOOL` | `1`、`0`、`object()` |
| `TO_BOOL_INT` | `True`、`""` |
| `TO_BOOL_LIST` | `()`、`(1,)` |
| `TO_BOOL_STR` | `b""`、`["x"]` |

最终验证：

```text
test_jit_specialization.py: 24 passed
test_oss_quick.py: 1 passed
```

## Benchmark 跑法

这次最终判断使用 wiki runbook 路线，不使用 jitlist：

- runner 注入 `cinderx`
- `CINDERX_COMPILE_AFTER=1000`
- `pyperformance --rigorous`
- 每次只跑一个容器，避免并发 benchmark 互相干扰

本地结果目录：

```text
/Users/thedk/Projects/cinderx-perf/perf/results/to-bool-real-ab/20260509-120409
```

主要对比文件：

| 文件 | 含义 |
| --- | --- |
| `recheck-baseline-second.json` | clean baseline 复测 |
| `full-baseline-clean-head.json` | clean baseline 全量参考 |
| `split-no-always-true.json` | 最终候选形态：摘除 `TO_BOOL_ALWAYS_TRUE` |
| `split-no-bool-pointer.json` | 关闭 bool pointer fast path |
| `split-no-flags-only.json` | 关闭 LIR flags-only producer |
| `split-no-layout.json` | 关闭 type-check hit fallthrough layout |
| `split-no-hir-branch-dup.json` | 关闭 HIR bool-phi branch duplication |

## 最终性能结果

最终候选相对 baseline：

| benchmark | ratio | 结论 |
| --- | ---: | --- |
| `deltablue` | `0.9476` | 约 `5.2%` faster |
| `chaos` | `0.9555` | 约 `4.4%` faster |
| `sqlglot_v2_parse` | `0.9740` | 约 `2.6%` faster |
| `scimark_lu` | `0.9911` | 约 `0.9%` faster |
| `nqueens` | `0.9958` | neutral/slightly faster |
| `go` | `1.0076` | 约 `0.8%` slower |
| `richards` | `1.0048` | neutral/slightly slower |
| `richards_super` | `1.0118` | 约 `1.2%` slower |
| `unpickle_pure_python` | `1.0091` | 约 `0.9%` slower |

结论：这不是 PR72 那种 `go` 2x speedup，而是一个更稳的真实收益补丁。收益集中在 `deltablue`、`chaos`、`sqlglot_v2_parse`，没有观察到最终候选里稳定超过 3% 的回退。

## 拆分测试结论

### 摘除 `TO_BOOL_ALWAYS_TRUE`

`TO_BOOL_ALWAYS_TRUE` 最终不保留。

原因：

- 它需要等价 CPython inline-cache type-version guard，不能裸信 opcode。
- 拆分后最终候选仍保留主要收益。
- 去掉它能降低 semantic / deopt 风险。

### 保留 bool pointer fast path

关闭 bool pointer fast path 后，相对最终候选：

| benchmark | no-bool-pointer / final |
| --- | ---: |
| `sqlglot_v2_parse` | `1.0351` |
| `nqueens` | `1.0334` |
| `scimark_sor` | `1.0332` |
| `deltablue` | `1.0147` |
| `go` | `1.0124` |
| `chaos` | `1.0113` |

结论：bool pointer fast path 是明确正收益项，保留。

### 保留 flags-only producer

关闭 LIR flags-only producer 后，相对最终候选：

| benchmark | no-flags-only / final |
| --- | ---: |
| `sqlglot_v2_parse` | `1.0313` |
| `nqueens` | `1.0189` |
| `richards_super` | `1.0182` |
| `richards` | `1.0178` |

结论：flags-only 是把 TO_BOOL 分支融合转成真实机器码收益的关键步骤，保留。

### 保留 layout 调整

关闭 type-check hit fallthrough layout 后，相对最终候选：

| benchmark | no-layout / final |
| --- | ---: |
| `deltablue` | `1.0274` |
| `sqlglot_v2_parse` | `1.0103` |
| `chaos` | `1.0102` |
| `scimark_fft` | `1.0317` |

虽然 `richards` / `richards_super` 变好，但主要收益项缩水，且 `scimark_fft` 波动中出现 3% 左右回退。最终保留 layout。

### 保留 HIR branch duplication

关闭 HIR bool-phi branch duplication 后，相对最终候选：

| benchmark | no-HIR-branch-dup / final |
| --- | ---: |
| `scimark_sparse_mat_mult` | `1.0605` |
| `scimark_fft` | `1.0309` |
| `deltablue` | `1.0181` |
| `sqlglot_v2_parse` | `1.0094` |

这个变体会让 `go` / `richards_super` 变好，但代价是主要收益项缩水，并在 `scimark_sparse_mat_mult` 出现明显慢项。最终保留 HIR branch duplication。

## 工程结论

这次优化的有效部分不是“相信 `TO_BOOL_*` 后硬 deopt”，而是：

1. 把 CPython 3.14 的 `TO_BOOL_*` 当成 profile hint。
2. 命中稳定类型时走窄 fast path。
3. miss 时回到 generic `IsTruthy`，不改变 Python 语义。
4. 再通过 HIR/LIR 分支融合删除中间 bool materialization。

这条路径能给部分 pyperformance benchmark 带来可见收益，同时避开 PR72 的错误加速陷阱。
