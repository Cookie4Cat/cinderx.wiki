# CPython 3.14 + CinderX JIT 实验归档

这页记录 2026-04-26 到 2026-04-27 这轮 `CPython 3.14 + CinderX JIT` 优化探索留下来的 GitHub 分支。这里的分支主要用途是 **保存实验内容和证据链**，不是直接作为 upstream PR 使用。

## 总体结论

这轮探索最有价值的收获有三类：

1. 建立了从 `CPython 3.14 specialized opcode / inline cache` 到 CinderX intake / HIR / LIR 消费情况的 type-info coverage audit 方法。
2. 跑通了几条完整优化样例：先确认 CPython specialization，再看 CinderX 是否消费，接着做窄 patch、补 focused tests，最后在 ARM64 上用 microbench + selected pyperformance 验证。
3. 把正向结果、弱正向结果和 negative result 都留下，方便后面继续按主题恢复。

## 单主题分支

| 分支 | 内容 | 状态 | 备注 |
| --- | --- | --- | --- |
| [`codex/opt-store-attr-instance-value-3144-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-store-attr-instance-value-3144-20260427) | `STORE_ATTR_INSTANCE_VALUE` fast path | positive | [记录页](https://github.com/Cookie4Cat/cinderx/wiki/JIT-STORE_ATTR_INSTANCE_VALUE)，ARM64 selected geomean 约 `1.12x faster` |
| [`codex/load-global-module-builtin-314-20260426`](https://github.com/Cookie4Cat/cinderx/tree/codex/load-global-module-builtin-314-20260426) | `LOAD_GLOBAL_MODULE / LOAD_GLOBAL_BUILTIN` guard policy | positive | 当前最值得继续推进的优化 |
| [`codex/opt-for-iter-list-tuple-314-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-for-iter-list-tuple-314-20260427) | `FOR_ITER_LIST / FOR_ITER_TUPLE` fast path | micro positive | pyperformance selected neutral |
| [`codex/opt-call-py-exact-args-314-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-call-py-exact-args-314-20260427) | `CALL_PY_EXACT_ARGS` specialized call path | sample / weak positive | 更适合作为流程样例 |
| [`codex/negative-store-subscr-list-int-314-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/negative-store-subscr-list-int-314-20260427) | `STORE_SUBSCR_LIST_INT` negative result 文档 | negative | 不保留代码 patch |
| [`codex/opt-arm64-load-addr-bl-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-arm64-load-addr-bl-20260427) | ARM64 `load_addr` / `bl(imm)` backend cleanup | neutral | codegen cleanup，macro benchmark 暂未显著 |
| [`codex/type-info-coverage-audit-20260426`](https://github.com/Cookie4Cat/cinderx/tree/codex/type-info-coverage-audit-20260426) | type-info coverage audit 工具和文档 | tooling | 用来系统找 “CPython 已采样但 CinderX 未消费” 的 gap |

## 总快照分支

这些分支保留了更大的实验上下文，主要用于回溯，不适合作为小 patch review：

| 分支 | 内容 |
| --- | --- |
| [`codex/call-py-exact-args-cpython3143-20260426`](https://github.com/Cookie4Cat/cinderx/tree/codex/call-py-exact-args-cpython3143-20260426) | `CALL_PY_EXACT_ARGS`、`FOR_ITER_LIST/TUPLE`、`STORE_SUBSCR_LIST_INT` negative doc 的合并实验快照 |
| [`codex/arm64-longrun-opt-20260426`](https://github.com/Cookie4Cat/cinderx/tree/codex/arm64-longrun-opt-20260426) | ARM64 longrun 混合实验，包括 backend cleanup 和 rebound global guard |

## STORE_ATTR_INSTANCE_VALUE

分支：[`codex/opt-store-attr-instance-value-3144-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-store-attr-instance-value-3144-20260427)

核心思路：

- 保留 CPython 3.14 的 `STORE_ATTR_INSTANCE_VALUE` specialized opcode。
- 从 inline cache 读取 `type_version + inline-value byte offset`。
- 在 HIR builder 里 lowering 到 `JITRT_StoreAttrInstanceValue` 窄 helper。
- helper 命中 exact inline-values layout 时直接覆盖 slot；否则 fallback 到 `PyObject_SetAttr`。

ARM64 结果：

| case | base | opt | 结果 |
| --- | ---: | ---: | --- |
| micro `store_attr_instance_value` | 1.06 ms | 691 us | 1.54x faster |
| `chaos` | 223 ms | 210 ms | 1.06x faster |
| `deltablue` | 15.3 ms | 13.7 ms | 1.12x faster |
| `nbody` | 305 ms | 288 ms | 1.06x faster |
| `richards` | 168 ms | 139 ms | 1.21x faster |
| `richards_super` | 204 ms | 162 ms | 1.26x faster |
| selected geomean | ref | opt | 1.12x faster |

结论：这是强 positive。它说明 CPython 3.14 inline cache 里的 layout 信息可以直接作为 CinderX lowering 的输入；当前版本还是 helper call，后续可继续下沉到 direct HIR/LIR memory store。

相关页面：

- [JIT-STORE_ATTR_INSTANCE_VALUE](https://github.com/Cookie4Cat/cinderx/wiki/JIT-STORE_ATTR_INSTANCE_VALUE)

## 1. LOAD_GLOBAL_MODULE / LOAD_GLOBAL_BUILTIN

分支：[`codex/load-global-module-builtin-314-20260426`](https://github.com/Cookie4Cat/cinderx/tree/codex/load-global-module-builtin-314-20260426)

核心思路：

- CinderX baseline 已经有 `LoadGlobalCached`，所以问题不是完全没 fast path。
- baseline 对 module global 和 builtin global 都使用 `GuardIs(value)`。
- 对会被同 module 函数 `STORE_GLOBAL` rebound 的 heap object module global，把 `GuardIs` 改成 `GuardType(exact)`。
- `LOAD_GLOBAL_BUILTIN` 保持 `GuardIs`，因为 `len` / `range` 这类 builtin identity 对后续 call specialization 很重要。

ARM64 结果：

| case | base | opt | 结果 |
| --- | ---: | ---: | --- |
| stable global micro | 87.32 ms | 86.92 ms | neutral |
| same-type rebound global micro | 211.39 ms | 139.95 ms | 1.51x faster |
| rebound deopt count | 840000 | 0 | deopt 消失 |
| `deltablue` pyperformance | 16.3 ms | 15.4 ms | 1.06x faster, significant |

结论：这是本轮最清晰的正向优化。它解决的是 “global cache 已经更新到新对象，但 identity guard 过强导致重复 deopt” 的问题。

相关页面：

- [JIT-Rebound-Global-Guards](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Rebound-Global-Guards)

## 2. FOR_ITER_LIST / FOR_ITER_TUPLE

分支：[`codex/opt-for-iter-list-tuple-314-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-for-iter-list-tuple-314-20260427)

核心思路：

- 保留 CPython 3.14 的 `FOR_ITER_LIST` / `FOR_ITER_TUPLE` specialized opcode。
- 在 HIR builder 里识别 exact list iterator / tuple iterator。
- 快路径直接读取 iterator 的 `it_seq`、`it_index`，bounds check 后从 backing array 取元素并更新 index。
- 不满足条件时回到原有 `InvokeIterNext`。

ARM64 结果：

| case | 结果 |
| --- | --- |
| list micro | 约 16% faster |
| tuple micro | 约 17% faster |
| selected pyperformance | not significant, no clear regression |
| `FOR_ITER_RANGE` | 暂未成功，记录为后续 gap |

结论：micro 信号明确，但 selected macro benchmark 暂时没有显著收益。适合作为后续继续研究 iterator family 的基础。

## 3. CALL_PY_EXACT_ARGS

分支：[`codex/opt-call-py-exact-args-314-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-call-py-exact-args-314-20260427)

核心思路：

- 保留 `CALL_PY_EXACT_ARGS` specialized opcode。
- 对普通 positional Python function call，加 `GuardType(TFunc)`。
- 用 `CallFlags::PyFunc` 标记 call target，避免 guard removal 把关键 callable guard 消掉。
- LIR lowering 能利用 Python function call path，避免部分 generic call glue。

结果：

- micro 有小幅收益。
- selected pyperformance 没有稳定显著收益。
- 更适合作为 “完整优化流程样例”：evidence -> patch -> focused correctness -> ARM validation。

结论：暂时不算强推荐优化，但它是很好的工程化模板。

## 4. STORE_SUBSCR_LIST_INT negative result

分支：[`codex/negative-store-subscr-list-int-314-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/negative-store-subscr-list-int-314-20260427)

这条只保留文档，不保留代码 patch。

尝试方向：

- 利用 CPython 3.14 的 list/int store-subscript 信息。
- 尝试跳过 generic `PyObject_SetItem` dispatch。

为什么暂不继续：

- micro / pyperformance 信号不稳定。
- exception semantics 和 fallback 边界更复杂。
- 早期 patch 有 regression 风险。

结论：这是有价值的 negative result，避免后续重复走同一条路。

## 5. ARM64 load_addr / bl(imm)

分支：[`codex/opt-arm64-load-addr-bl-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-arm64-load-addr-bl-20260427)

核心思路：

- AArch64 immediate call target 尽量保留到 codegen，用 `bl(imm)`，交给 asmjit relaxation 决定 direct branch 或 address-table fallback。
- object pointer / absolute address load 使用 `load_addr` relocation 形式。
- `rewriteCallInput()` 在 AArch64 上不再强制把 immediate call target rewrite 到 temp register。

结果：

- build / JIT smoke 通过。
- selected pyperformance 没有显著 macro change。

结论：更像 backend cleanup 和后续 instruction-count 优化基础，不是当前已有强 macro 收益的 standalone optimization。

## 6. Type-info coverage audit

分支：[`codex/type-info-coverage-audit-20260426`](https://github.com/Cookie4Cat/cinderx/tree/codex/type-info-coverage-audit-20260426)

目标：系统化找出：

> CPython 3.14 inline cache / specialized bytecode 已经采到的类型信息，哪些还没有被 CinderX intake / HIR / simplify / LIR 消费。

产物：

- `cinderx/TestScripts/jit_type_info_coverage_audit.py`
- `cinderx/Docs/Jit/type_info_coverage_audit.md`

这个 audit 是后续继续找优化点的入口，不是单个优化 patch。

## 推荐后续阅读顺序

1. `LOAD_GLOBAL_MODULE / BUILTIN`：最完整的正向样例。
2. `FOR_ITER_LIST / TUPLE`：micro 明确，但 macro 还需要找更好 workload。
3. `CALL_PY_EXACT_ARGS`：流程样例。
4. `STORE_SUBSCR_LIST_INT`：negative result。
5. `type-info coverage audit`：继续找下一批 gap。
6. ARM64 `load_addr / bl(imm)`：backend/codegen 方向的后续基础。

## 官方优化研究文档

长版官方 2/3/4 月优化 commit study 没有放在 wiki 全文里，而是保存到了 repo 分支：

- [codex/official-cinderx-314-optimization-study-20260427/docs/cinderx-314-optimization-study](https://github.com/Cookie4Cat/cinderx/tree/codex/official-cinderx-314-optimization-study-20260427/docs/cinderx-314-optimization-study)

这套文档包含 30 个 Markdown 文件，保留了 commit deep review、layer 横向总结和 benchmark 总结。

