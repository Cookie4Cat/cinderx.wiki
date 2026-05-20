# `UNPACK_SEQUENCE` tuple/list fast path 复盘

这页记录 commit `e90e71f550e8bd82ef73c9894acc817cf86d70d6`
`Keep tuple and list unpack on fast path` 的当前复盘结论。

## 当前结论

这是一个值得保留的 targeted optimization。

它没有被本轮 20 个 pyperformance 目标用例覆盖，所以自动筛选表里只显示成
`no_signal / C`：

- 20 项内最好信号：`go +1.906%`
- 20 项 geo：`-0.563%`
- 20 项内明显回退：`deltablue -6.987%`

但在 dedicated `unpack_sequence` benchmark 上，它准确命中了目标形状：

- parent median：`11.640 ns`
- candidate median：`2.079 ns`
- speedup：`5.60x`，即 `+459.9%`

因此这个 commit 应按 `manual-priority / benchmark-suite-missing /
targeted-micro-positive` 处理，不能因为 20 项筛选里信号弱而直接丢掉。

## Benchmark 形状

`pyperformance` 的 `unpack_sequence` 用例本身是手写展开的重复 unpack：

```python
def do_unpacking(loops, to_unpack):
    for _ in range(loops):
        # 400 unpackings
        a, b, c, d, e, f, g, h, i, j = to_unpack
        a, b, c, d, e, f, g, h, i, j = to_unpack
        ...
```

两个入口分别传入 tuple 和 list：

- `bench_tuple_unpacking()` -> `do_unpacking(loops, tuple)`
- `bench_list_unpacking()` -> `do_unpacking(loops, list)`

优化前的主要问题是 specialized opcode 的 monomorphic pre-guard 让同一个 hot
function 里的另一类容器形状容易掉出 fast path。这个 commit 把 tuple/list 都保留在
同一个 `UNPACK_SEQUENCE` helper 的 fast path 里。

## 实现思路

核心变化不是重写 Python unpack 语义，而是调整 JIT 对 specialized unpack opcode 的
消费方式：

- `UNPACK_SEQUENCE_TUPLE` / `UNPACK_SEQUENCE_LIST` 不再先生成只能接受单一
  exact type 的硬 guard。
- specialized opcode 只决定 tuple-first 还是 list-first 的 branch order。
- exact tuple path 使用 tuple item storage。
- exact list path 使用 `ob_item`。
- 两条 fast path 共享长度检查。
- 非 exact tuple/list、长度不匹配等情况仍 deopt / fallback 到
  `UNPACK_SEQUENCE` 的解释器语义。

## 成本

这个优化的 code size 和 compile time 都会上升，但当前看可以接受：

| 指标 | parent | candidate | delta |
| --- | ---: | ---: | ---: |
| `__main__:do_unpacking` compile time | `459.346 ms` | `741.841 ms` | `+61.5%` |
| `__main__:do_unpacking` code size | `47,528 B` | `86,888 B` | `+82.8%` |

这里 code size 增长不到 2 倍，但换来 `unpack_sequence` 上 `5.60x` 的 targeted
收益。对这个专门手写展开的 benchmark 形状来说，成本和收益是匹配的。

## 正确性证据

当前已经做过三层验证。

### 1. Differential semantic probe

对解释器结果和 forced-JIT 结果做了对比，已覆盖：

- exact tuple/list 正例
- tuple subclass / list subclass fallback
- generator fallback
- custom iterable fallback
- 短序列 / 长序列长度错误
- bad iterable 异常传播
- 简单 returned-object lifetime / refcount smoke

结果：未发现 mismatch。

仍需补的边界：

- `UNPACK_EX`
- `Py_GIL_DISABLED`
- 更大范围的 deopt stack-state 覆盖
- 和后续 upstream arbitrary-iterable unpack helper 的交互

### 2. HIR / LIR dump

HIR/LIR 显示目标形状符合预期：

- `CondBranchCheckType<TupleExact>`
- `CondBranchCheckType<ListExact>`
- tuple path：`LoadFieldAddress`
- list path：`LoadField<ob_item@24>`
- shared path：`LoadVarObjectSize == 10`
- shared item loads：10 个 `LoadArrayItem`
- miss path：`Deopt { Descr 'UNPACK_SEQUENCE' }`

### 3. AArch64 machine code dump

`objdump` 也能对应到相同结构：

- `[x22, #8]` 检查 `ob_type`
- tuple path 用 `add x0, x22, #0x20` 定位 tuple item 区
- list path 用 `ldr x0, [x22, #24]` 读取 `ob_item`
- `[x22, #16]` 和 `#0xa` 做长度比较
- item loads 从选中的 array base 直接 `ldr`

这说明 JIT 编译出来的机器码和 HIR 里的 tuple/list fast path、长度 guard、deopt
fallback 是一致的。

## 风险判断

这不是“证明完全正确”的状态，但已经从高不确定性降到可回放候选。

当前风险主要集中在：

- 这类手写展开 workload 会放大 code size。
- 如果后续尝试 hoist 重复 guard / length check，会引入新的 deopt dominance 和
  frame-state 风险。
- 当前验证还没有覆盖所有 unpack 语义，特别是 `UNPACK_EX` 和 free-threading 变体。

因此回放时建议：

1. 先保持原始优化范围，不叠加新的 guard-hoisting 优化。
2. 补齐 focused correctness tests。
3. 用 dedicated `unpack_sequence` A/B 验证 parent vs candidate。
4. 再决定是否进一步做 code-size 缩减。

## 后续机会

更进一步的优化方向主要是减少重复展开造成的 code size：

- 在同一个基本块或循环里，对同一个 `to_unpack` 重复出现的 unpack，复用 type /
  length guard。
- 根据 CPython specialized opcode 反馈选择 tuple-first 或 list-first branch order。
- 只在观测到 tuple/list 混合形状时生成双分支，否则保持单分支以控制 code size。

这些方向有潜力，但正确性风险比当前 commit 高。当前复盘结论是：先回放原始优化和
测试，再单独评估下一层优化。
