# 让 `BINARY_OP_SUBTRACT_INT` 在混合数值场景下继续留在 JIT 中执行

## 背景

`CPython 3.14` 的 `BINARY_OP_SUBTRACT_INT` specialization 可以看作一种 profile 提示：解释器认为这里经常在做整数减法。

此前 `CinderX` 会把它直接硬化成 exact `long` guard。一旦热路径里出现 `int/float` 混用，就会频繁触发 deopt。`raytrace` 里的 `Point.__sub__` 恰好属于这种模式，因此会被数值 deopt 明显拖慢。

## 改动思路

这个优化不是简单去掉 guard，而是把策略改成：

- 如果操作数已经静态收窄成 exact `long`，继续保留原来的整数快路径
- 如果操作数还没有静态收窄成 exact `long`，不再立刻 deopt
- 改为 lowering 到一个很窄的 subtract helper

这个 helper 只处理最常见的几种情况：

- exact `int - int`
- exact `float - float`
- exact `int/float` 混合减法

只有真的超出这组模式时，才回退到 `PyNumber_Subtract()`。

## 为什么这样做

这个优化的核心不是“把所有数值 guard 全放松”，而是把：

- **失败就退解释器**

改成：

- **先在 JIT 内处理常见混合数值场景**
- **只对真正泛化的情况 fallback**

这样可以保留对 `raytrace` 这种混合数值 workload 的收益，同时避免重新引入更大范围的数值 benchmark 回退。

## 效果

这条改动主要改善了 `raytrace` 中 `Point.__sub__` 一类热点，并且相比之前“一刀切去掉数值 guard”的实验版本，对 `float`、`nbody`、`fannkuch` 的回退更可控。

## 测试与验证

目前这条优化主要依赖：

- focused `raytrace` timing
- 真实 `pyperformance raytrace`
- 数值 guardrail benchmark（如 `float`、`nbody`、`fannkuch`）

它更偏 benchmark-driven optimization，目前还没有像前两项 attribute specialization 那样补完整的多层 correctness test，因此在工程成熟度上也更适合单独观察和继续演进。
