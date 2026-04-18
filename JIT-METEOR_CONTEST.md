# 优化 `meteor_contest` 的容器 fast path

`meteor_contest` 的核心热点在 `solve()`。真实 worker 和 focused HIR 都显示，这个函数里有一批很稳定的容器操作：

- `curr_board[:]`
- `curr_board[ci] = p`
- `n_pieces_left[:]`
- `min(n_free)`

这些路径原本会落回比较泛化的 subscript / slice / builtin 调用逻辑。对 `meteor_contest` 来说，热点非常集中，而且输入形状也很稳定，所以比较适合做保守的、形状明确的 fast path。

## 这次做了什么

### 1. 接住 `BINARY_OP_SUBSCR_LIST_SLICE`
把 `CPython 3.14` 的 `BINARY_OP_SUBSCR_LIST_SLICE` specialization 真正接进 CinderX。

这次只优化最热、也最保守的形状：

- exact `list`
- exact `[:]` full-copy

命中时直接走 `PyList_GetSlice(list, 0, len)`；其余任何 slice 形状都回退到 `PyObject_GetItem()`，保持 Python slicing 语义不变。

### 2. 接住 exact `list[int]`
对 `BINARY_SUBSCR_LIST_INT` 增加了 runtime helper：

- exact `list`
- exact `int`
- 非负索引

命中时直接走 list fast path；负索引、越界或非 exact 类型一律 fallback 到 `PyObject_GetItem()`。

### 3. 接住 exact `list[idx] = value`
对 `STORE_SUBSCR_LIST_INT` 增加了 runtime helper：

- exact `list`
- exact `int`
- 非负索引

命中时直接更新 list 项；不满足条件时回退到 `PyObject_SetItem()`。

### 4. 把一元 `min()` 收成窄 helper
把 `min(x)` 的一元调用，在 `Simplify` 里改写成专门 helper。

helper 只对这类场景做快路径：

- exact `set`
- exact `frozenset`
- 元素是 exact `int`

命中时用 `_PySet_NextEntry()` 在 C++ 里直接找最小元素；其它情况继续回退到通用迭代语义。

## 为什么这条线比较稳

这次没有去重写 `frozenset <=` 或 `free - fp` 这些更复杂的集合语义，而是只挑了：

- 形状稳定
- fallback 明确
- 命中热点但语义边界简单

的几条容器路径。

这也是为什么这条优化比后面几次更激进的 `subset/difference` helper 尝试更稳，更适合作为独立分支保留。

## 效果

在 ARM 真实 `pyperformance` worker 上，`meteor_contest` 从：

- baseline: `182.734 ms`

提升到：

- optimized: `171 ms`

总提升约 **6.4%**。

## 验证

这条分支补了三层验证：

- Python 语义测试
  - specialized opcode 是否真实出现
  - `list[:]` 是否返回新 list
  - `min(set/frozenset)` 结果是否正确
  - `list[int]` 和 `list[idx] = value` 是否保持语义

- HIR 测试
  - `BINARY_OP_SUBSCR_LIST_SLICE` 是否 lowering 成 `JITRT_BinarySubscrListSlice`
  - `min(x)` 是否 lowering 成 `JITRT_MinSingleArg`
  - `STORE_SUBSCR_LIST_INT` 是否 lowering 成 `JITRT_StoreSubscrListInt`

- Runtime helper focused tests
  - fast path 命中时行为正确
  - 不满足条件时 fallback 行为正确
  - 越界和负索引等边界条件仍保持 Python 语义

## 分支

- [codex/meteor-contest-fastpaths](https://github.com/Cookie4Cat/cinderx/tree/codex/meteor-contest-fastpaths)
