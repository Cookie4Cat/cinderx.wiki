# 对会重绑定的模块全局使用 exact-type guard

## 背景

`CinderX` 之前对 fast-path `LOAD_GLOBAL` 一律使用 `GuardIs`，也就是把“全局对象 identity 不变”当成稳定假设。

这个策略对模块级单例很合适，但对像 `deltablue` 里的 `planner` 这种全局就不够友好：

- 它会在模块函数里被多次 `STORE_GLOBAL`
- 每次都会被重绑定成同一个 exact heap type 的新实例

这种情况下，`GuardIs` 会让 JIT 在语义完全稳定的情况下仍然不断 deopt。

## 改动思路

这个优化在 `emitLoadGlobal()` 中增加了一层保守判定：

如果一个模块全局满足以下条件：

- 当前值是 heap object
- 不是 immortal object
- 同模块函数里存在对同名全局的 `STORE_GLOBAL`

那么 fast path 不再用 `GuardIs`，而是改成 `GuardType(exact)`。

如果不满足这些条件，仍保留原来的 `GuardIs`，因此像 `richards` 里的稳定模块单例不会被这条策略误伤。

## 为什么这样做

这个优化的核心不是“放宽 guard”，而是区分两类语义：

- **稳定单例**：identity 稳定，继续用 `GuardIs`
- **重绑定但类型稳定的全局**：identity 不稳定，但 exact type 稳定，改用 `GuardType(exact)`

这样可以把“真正会重绑定的对象全局”和“只是在模块级长期存活的单例”区分开来。

## 效果

这条改动主要提升了 `deltablue`，因为它直接打中了 `planner` 这类全局反复重绑定的热点；同时对 `richards` 这种不重绑定的模块级单例基本不产生影响。

## 测试

目前补了两层验证：

- Python 语义测试：验证重绑定全局后语义仍正确
- HIR 测试：验证重绑定全局会生成 `LOAD_GLOBAL_TYPE:*`，而稳定全局仍保留 `LOAD_GLOBAL:*`
