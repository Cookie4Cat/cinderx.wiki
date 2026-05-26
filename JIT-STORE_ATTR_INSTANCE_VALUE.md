# JIT: STORE_ATTR_INSTANCE_VALUE

## 背景

这条分支保存 `CPython 3.14 + CinderX` 对 `STORE_ATTR_INSTANCE_VALUE` 的一次完整优化样例。

CPython 3.14 已经会把 hot instance attribute store 特化成 `STORE_ATTR_INSTANCE_VALUE`，并在 inline cache 里记录：

- `counter`
- `type_version`
- inline value byte `offset`

在当前 `meta/main` baseline 里，CinderX intake 会把这个 specialized opcode 抹平，HIR builder 仍然生成 generic `StoreAttr`，后续 simplify 变成 `StoreAttrCached`。也就是说，CPython 已经采到的 type/layout 信息没有进入 CinderX 的 JIT lowering。

## 分支

- 分支：[`codex/opt-store-attr-instance-value-3144-20260427`](https://github.com/Cookie4Cat/cinderx/tree/codex/opt-store-attr-instance-value-3144-20260427)
- base：`meta/main` at `c80c988fbd35cc5cdbc5e6658edfa53d5c9da520`
- commit：`1e2d8d89 JIT: specialize STORE_ATTR_INSTANCE_VALUE`
- Python truth source：`/opt/python-3.14.4/bin/python3.14`
- ARM server result dir：`/root/work/cinderx-next3-3144-20260427/results/`
- 版本口径：这是历史实验环境记录，不作为 JIT Correctness Validation Strategy 的策略基线；正确性策略基线以 `CPython 3.14.3 (GIL build)` 为准。

## 改动内容

### 1. Bytecode intake

`BytecodeInstruction::specializedOpcode()` 新增保留 `STORE_ATTR_INSTANCE_VALUE`，避免它在进入 HIR 前被 `unspecialize()`。

同时新增 inline cache payload 读取 helper：

- `inlineCacheEntry(index)`
- `inlineCacheEntry32(index)`

CPython 3.14 的 `_Py_CODEUNIT` 是 union，所以读取 cache payload 时使用 `.cache` 字段。

### 2. HIR builder lowering

`HIRBuilder::emitStoreAttr()` 在 `specialized_opcodes` 打开且当前 opcode 是 `STORE_ATTR_INSTANCE_VALUE` 时读取 CPython inline cache：

- `type_version = inlineCacheEntry32(1)`
- `value_offset = inlineCacheEntry(3)`

然后 lowering 成：

```text
CallStatic<JITRT_StoreAttrInstanceValue>(receiver, value, type_version, value_offset, name)
CheckNeg
```

如果 `type_version == 0`，继续走原来的 generic `StoreAttr`。

### 3. Runtime helper

新增 `JITRT_StoreAttrInstanceValue()`。fast path 命中条件：

- `type_version != 0`
- `Py_TYPE(obj)->tp_version_tag == type_version`
- type 有 `Py_TPFLAGS_INLINE_VALUES`
- managed dict 没有 materialize：`_PyObject_GetManagedDict(obj) == nullptr`
- `_PyObject_InlineValues(obj)->valid`

命中后直接用 cached byte offset 定位 inline value slot：

```text
value_ptr = (PyObject**)(((char*)obj) + value_offset)
old_value = *value_ptr
*value_ptr = Py_NewRef(value)
```

如果 old slot 是 `nullptr`，调用 `_PyDictValues_AddToInsertionOrder()` 维护 insertion order；否则 `Py_DECREF(old_value)`。

任何条件不满足都 fallback 到 `PyObject_SetAttr(obj, name, value)`。

## 正确性边界

这版是窄 fast path，不试图覆盖所有 attribute store：

- descriptor / property setter：fallback
- subclass / wrong type version：fallback
- materialized `__dict__`：fallback
- inline values invalid：fallback
- free-threading build：fallback 到 `PyObject_SetAttr`

正确性验证额外覆盖了：

- overwrite existing inline value
- first assignment and insertion order
- materialized `__dict__`
- subclass/type miss
- property setter fallback

## Evidence

动态采样里 `STORE_ATTR_INSTANCE_VALUE` 是 very hot gap：selected workload 采样约 `18,094,628` 次，主要集中在 `richards` task state 更新。

baseline micro HIR：

```text
StoreAttr<"x">
StoreAttr<"y">
...
StoreAttrCached<"x">
StoreAttrCached<"y">
```

opt micro HIR：

```text
CallStatic<JITRT_StoreAttrInstanceValue(..., 5)> v1 v2 type_version offset "x"
CheckNeg
CallStatic<JITRT_StoreAttrInstanceValue(..., 5)> v1 v19 type_version offset "y"
CheckNeg
```

## 测试

远端 focused correctness：通过。

repo test：

```text
python -m unittest test_cinderx.test_jit_specialization.SpecializationTests.test_store_attr_instance_value
```

完整 specialization test：

```text
python -m unittest test_cinderx.test_jit_specialization
Ran 19 tests in 0.123s: OK
```

JIT smoke：

```text
jit_enabled=True
hot_compiled=True
callee_compiled=True
```

## 性能结果

ARM64 server（历史实验环境，不作为策略基线），CPython 3.14.4，CinderX JIT enabled。

### Microbench

```text
store_attr_instance_value: 1.06 ms -> 691 us, 1.54x faster
```

### Selected pyperformance

注意：正式结果使用 pyperformance-created worker venv，并在 `venv create` 后把待测 CinderX 配进 worker site-packages；driver venv 保持干净，避免 pyperformance manager / 准备阶段也被 CinderX/JIT 影响。

```text
chaos          223 ms -> 210 ms, 1.06x faster
deltablue      15.3 ms -> 13.7 ms, 1.12x faster
nbody          305 ms -> 288 ms, 1.06x faster
raytrace       1.81 s -> 1.79 s, not significant
richards       168 ms -> 139 ms, 1.21x faster
richards_super 204 ms -> 162 ms, 1.26x faster
geomean        1.12x faster
```

## 结论

这是一个 positive optimization。它证明了一个很实用的方法：

> CPython 3.14 inline cache 里已经稳定存在的 `type_version + layout offset`，可以作为 CinderX HIR lowering 的直接输入。

这版还不是最终形态，因为 fast path 仍然是 helper call。后续可继续把命中路径下沉到 direct HIR/LIR memory store，但当前 helper 版已经在 store-heavy benchmark 上有稳定 macro 收益。

## 后续方向

- 把 helper fast path 降到 direct HIR/LIR store，减少 C call overhead。
- 继续审 `LOAD_ATTR_SLOT`，同样利用 `type_version + offset`。
- 审 `STORE_ATTR_SLOT` / `STORE_ATTR_WITH_HINT`，但 correctness 边界要更谨慎。
