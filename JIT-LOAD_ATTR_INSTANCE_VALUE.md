# 利用 CPython 3.14 的 `LOAD_ATTR_INSTANCE_VALUE` / `STORE_ATTR_INSTANCE_VALUE`

## 背景

`CPython 3.14` 已经会把一部分热点实例属性访问特化成 `LOAD_ATTR_INSTANCE_VALUE` 和 `STORE_ATTR_INSTANCE_VALUE`，并在 inline cache 中记录：

- `type_version`
- 字段 `offset`

此前 `CinderX` 在字节码进入 HIR 前会把这类 specialization 抹平，导致 JIT 仍然走通用 attribute runtime 路径。对 `richards`、`deltablue` 这类对象字段访问密集的 workload，这意味着 3.14 已经探测好的对象布局信息没有被利用起来。

## 改动思路

这个优化做了三件事：

1. 在 bytecode intake 中保留 `LOAD_ATTR_INSTANCE_VALUE` 和 `STORE_ATTR_INSTANCE_VALUE`
2. 在 HIR lowering 中把它们改写成专门的 runtime helper
3. 复用 3.14 inline cache 中已有的 `type_version` 和 `offset`

命中 fast path 时，helper 直接按 inline-values 布局访问对象字段；任一条件不满足时，回退到 `PyObject_GetAttr()` / `PyObject_SetAttr()`。

## 正确性边界

fast path 只在以下条件都成立时命中：

- owner type 的 `tp_version_tag` 匹配
- `Py_TPFLAGS_INLINE_VALUES`
- `tp_dictoffset < 0`
- `_PyObject_InlineValues(...)->valid`
- `store` 路径额外要求没有 `managed dict`

任一条件不满足时，直接回退到通用 Python API，因此语义保持保守。

### 已知反例：protected region 中的 `AttributeError`

这里的“回退到通用 Python API”只说明对象属性访问语义本身保守，不自动说明异常传播边保守。`CPython 3.14` 使用 `co_exceptiontable` 表示 `try` / `except` / `finally` / `with` 的 protected range；如果 `LOAD_ATTR_INSTANCE_VALUE` 位于 protected region 内，helper fallback 抛出的 `AttributeError` 必须仍然被当前 frame 的 handler 捕获。

曾经出现过一个 pyperformance 准备阶段反例：`pyperformance._benchmark.Benchmark.requirements_lockfile` 是一个 property，getter 内部用 `try/except AttributeError` 处理缺失的 `_lockfile`。

```python
class BenchLike:
    @property
    def requirements_lockfile(self):
        try:
            return self._lockfile
        except AttributeError:
            self._lockfile = "created"
            return self._lockfile
```

正确行为是 fresh object 上的 `hasattr(obj, "requirements_lockfile")` 返回 `True`，并由 property getter 自己初始化 `_lockfile`。错误 lowering 会让 helper fallback 抛出的 `AttributeError` 没有进入 getter 的 same-frame `except AttributeError`，而是逃到外层 `hasattr()`；于是 `hasattr()` 返回 `False`，pyperformance 后续把 `Benchmark` 对象误当成 requirements 参数处理，最终在 `ensure_reqs(*requirements)` 处报 `TypeError`。

因此这个优化的额外边界是：如果 specialized attr opcode 位于 `co_exceptiontable` protected range 内，必须证明 helper fallback 的 exception edge 与原 bytecode 等价；如果不能证明，就应在该 protected region 内回退到 generic `LoadAttr` / `StoreAttr` lowering。

## 效果

这条优化主要降低的是实例字段访问的通用 runtime 开销。对 `richards`、`deltablue` 这类对象字段访问密集的 workload，有一轮稳定而明显的收益。

## 测试

这一项补了三层验证：

- Python 语义测试：验证 load/store、缺失属性、类版本变化后的 fallback 语义
- HIR 测试：验证 specialized opcode 确实 lowering 成专门 helper，而不是回到普通 `LoadAttr` / `StoreAttr`
- RuntimeTests：直接用真实 3.14 inline-cache 元数据验证 fast path 和 fallback 行为
- protected-region 回归测试：验证 property getter 内部捕获 `AttributeError` 时，specialized attr lowering 不会让异常逃到外层 `hasattr()` / `getattr()`
