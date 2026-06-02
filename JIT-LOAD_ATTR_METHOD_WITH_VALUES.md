# 利用 CPython 3.14 的 `LOAD_ATTR_METHOD_WITH_VALUES`

## 背景

`CPython 3.14` 会把一部分稳定的实例方法访问特化成 `LOAD_ATTR_METHOD_WITH_VALUES`，并在 inline cache 里记录：

- `type_version`
- `keys_version`
- 缓存的 descriptor

此前 `CinderX` 在字节码进入 HIR 前会把这类 specialization 抹平，JIT 最终还是走通用的 method lookup 路径。对 `richards`、`deltablue` 这种小方法调用频繁的 workload，这意味着已经由 3.14 识别出的稳定 method-load 信息没有被利用起来。

## 改动思路

这个优化做了三件事：

1. 在 bytecode intake 中保留 `LOAD_ATTR_METHOD_WITH_VALUES`
2. 在 HIR lowering 中把它改写成专门的 helper call
3. 复用 3.14 inline cache 中的 `type_version`、`keys_version` 和 descriptor 信息

命中 fast path 时，helper 直接返回 `{callable, self}`，保持和现有 `CALL_METHOD` 契约兼容；任一条件不满足时，回退到通用 method lookup 路径。

## 正确性边界

fast path 只在以下条件都成立时命中：

- owner type 的 `tp_version_tag` 匹配
- 对象使用 `inline values`
- `_PyObject_InlineValues(...)->valid` 为真
- heap type 的 shared keys version 匹配
- 缓存的 descriptor 仍然是 method descriptor

任一条件不满足时，回退到已有的通用逻辑，因此不会改写 Python 语义。

## 正确性陷阱：不要在编译期解引用缓存的 descriptor

inline cache 里的 descriptor 是 borrowed 指针，它“仍是 method descriptor”这个前提只有运行时 helper 校验完 `type_version` / `keys_version` 之后才成立。

因此 HIR lowering 复用这个 descriptor 时，只能把它当作不透明裸指针常量（`Type::fromCPtr(...)`）原样传给 helper，不能在 build HIR 期间 `Type::fromObject(...)` 给它定型——后者会立刻解引用（读 `ob_type` / refcount），在 guard 生效前就可能踩到一个 stale / 已失效的 `PyObject*`。

这是一次真实回归（test_ordered_dict）。完整反面分析见 [Correctness Contract 的 Worked Failure Mode](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract) Case 1。

## 效果

这条优化主要降低的是 method-load / attr-glue 成本。对 `richards` 和 `deltablue` 这类“外层对象调度 + 小方法调用”型 benchmark，能够带来一轮稳定的正收益。

## 测试

这一项补了三层验证：

- Python 语义测试：验证正常命中、实例遮蔽、类版本变化后的语义
- HIR 测试：验证 specialized opcode 被 lowering 成专门 helper，而不是回到普通 `LoadMethod`；并断言传给 helper 的 descriptor 参数是 `CPtr` 常量，而不是定型后的 object-spec
- Runtime helper 测试：验证 fast path 以及 `type_version` / `keys_version` / descriptor 不匹配时的 fallback
