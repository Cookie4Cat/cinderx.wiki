# TO_BOOL_BOOL 错误优化反面案例

这次 `TO_BOOL` bool 特化的研究结论很明确：PR72 里看到的 `go` 大幅加速不是有效优化，而是一个 JIT 语义错误造成的 false-positive speedup。

它值得作为反面案例保留下来，因为它同时踩中了几个 JIT 性能优化里最容易误判的点：

- benchmark 变快了，但程序路径和结果变了。
- HIR 看起来更短了，但关键 guard 没有真正约束后续使用。
- pyperformance 跑法和 jitlist/module name 没有完全对齐时，本地复现会失败。
- ARM/Kunpeng 上的真实性能差异会放大错误优化的吸引力。

## 背景

目标优化是消费 CPython 3.14 的 `TO_BOOL_*` specialized opcode，把通用 truthiness lowering 缩窄到更便宜的路径。

安全版本只应该保留这些特化：

- `TO_BOOL_BOOL`
- `TO_BOOL_INT`
- `TO_BOOL_LIST`
- `TO_BOOL_STR`

其中 `TO_BOOL_NONE` 暂不保留，因为之前验证过它会让一些用例持续 deopt；`TO_BOOL_ALWAYS_TRUE` 只能作为独立实验，不能在没有 CPython cache/version 等价 guard 的情况下进入主补丁。

## 错误实现

PR72 中最关键的问题出在 `TO_BOOL_BOOL` 的 lowering 形态上：

```cpp
case TO_BOOL_BOOL:
  tc.emit<GuardType>(operand, TBool, operand, tc.frame);
  tc.frame.stack.push(operand);
  return;
```

表面看这里给 operand 加了 `GuardType(TBool)`，但实际有两个问题：

- `GuardType` 的结果没有被消费。
- 后续栈上继续使用的是原始 `operand`，也没有 `UseType` 把类型依赖钉住。

因此优化和 DCE 之后，这个 guard 可以被消掉。最终条件分支可能退化成“把原始对象指针和 `Py_True` 单例比较”，而不是 Python 语义里的 truthiness。

这会把 truthy 的非 bool 对象误判成 false。

## 最小反例

最小 Python 形态：

```python
def f(x):
    if x:
        return 1
    return 0
```

用 `True` warmup，使字节码特化成 `TO_BOOL_BOOL` 并触发 JIT 编译后，PR72 head 的错误行为是：

| 输入 | Python 语义 | 错误 JIT 结果 |
| --- | ---: | ---: |
| `True` | `1` | `1` |
| `False` | `0` | `0` |
| `1` | `1` | `0` |
| `[1]` | `1` | `0` |
| `object()` | `1` | `0` |

本地复现时，错误版本的 HIR opcode counts 里已经看不到 `GuardType`，只剩下分支和单例比较形态：

```text
Branch=1
CondBranch=2
PrimitiveCompare=1
LoadArg=1
LoadConst=3
```

这个结果说明：所谓 bool fast path 实际上没有保住 exact-bool guard。

## go 为什么会快

`pyperformance` 的 `go` benchmark 中，热点路径有这样的调用：

```python
if self.board.useful(pos):
    ...
```

关键点是 `Board.useful()` 的返回值并不总是 `bool`。Python 的 `and/or` 返回的是操作数本身，不会强制装箱成 `True` / `False`。因此 `Board.useful()` 在热点路径里会返回 truthy 的非 bool 整数，例如 `1`、`2`、`3`、`4`。

在错误 JIT 里，这些非零整数会被当成 false，导致搜索路径被剪掉，模拟次数减少，benchmark 当然会变快，但程序已经不是同一个程序。

一次 Kunpeng 复现中，`versus_cpu()` 路径的返回分布如下：

| 返回类型和值 | 次数 |
| --- | ---: |
| `bool True` | 28199 |
| `int 0` | 22560 |
| `int 1` | 6496 |
| `int 2` | 2013 |
| `int 3` | 317 |
| `bool False` | 53 |
| `int 4` | 20 |

这些 `int 1/2/3/4` 正是错误优化改变控制流的入口。

## 正确复现条件

这次复现能否命中错误窗口，对运行方式非常敏感。有效复现条件是：

```bash
PYTHONJITAUTO=8
PYTHONJITLISTFILE=/path/to/jitlist
PYTHONJITENABLEJITLISTWILDCARDS=1
```

`jitlist` 内容只配置：

```text
__main__:*
```

同时需要让 benchmark 源码以 `__name__ == "__main__"` 的模块名执行。否则 HIR 里会出现类似 `bm_go:Board.useful` 的 fullname，此时 `__main__:*` 不匹配，实际编译窗口和 PR72 穿刺时不一致。

PR72 对比点：

- base: `cc95f63e85ccc2f69759f7125f19f264a8b4c4a4`
- head: `60e7f342d970ad8b48fa96cc0c92e35b766573b5`

固定：

- `PYTHONJITAUTO=8`
- warmups = `8`
- jitlist = `__main__:*`
- wildcard 环境变量打开

## 复现结果

Kunpeng 920 上，PR72 base/head 的 `go` pyperf 对比能稳定复现大幅提升：

| 机器 | 版本 | go 时间 |
| --- | --- | ---: |
| Kunpeng 920 | PR72 base | `414 ms +- 9 ms` |
| Kunpeng 920 | PR72 head | `210 ms +- 9 ms` |

表面上约 `1.97x faster`，但 controlled loop 同时显示程序状态已经变化：

| 版本 | 单次时间 | result | TIMESTAMP | MOVES |
| --- | ---: | ---: | ---: | ---: |
| PR72 base | `~0.408s` | `5` | `1378003` | `363817` |
| PR72 head | `~0.204s` | `1` | `915654` | `213418` |

本地 MacBook + arm64 容器中，用 GCC14 构建 PR72 base/head 后也能复现同样错误方向：

| 版本 | 单次时间 | result | TIMESTAMP | MOVES |
| --- | ---: | ---: | ---: | ---: |
| PR72 base | `0.0561s` | `5` | `1378003` | `363817` |
| PR72 head | `0.0271s` | `1` | `915654` | `213418` |

本地也能验证 HIR 形态变化。PR72 base 中多个热点函数仍保留 `IsTruthy`，PR72 head 中这些 `IsTruthy` 大量消失：

| 函数 | PR72 base `IsTruthy` | PR72 head `IsTruthy` |
| --- | ---: | ---: |
| `Board.useful_fast` | 1 | 0 |
| `Board.useful` | 2 | 1 |
| `EmptySet.random_choice` | 1 | 0 |
| `UCTNode.play` | 1 | 0 |
| `UCTNode.select` | 2 | 1 |
| `UCTNode.score` | 1 | 0 |

这说明本地可以用来验证优化方向和错误窗口，但最终性能结论仍应以 Kunpeng 目标机器为准。

## 本地最初为什么没复现

最初本地跑法没有复现 PR72 的“优化奇迹”，原因不是优化不存在，而是运行条件不一致：

- 通过 `pyperformance` runner 运行时，HIR fullname 是 `bm_go:...`，不是 `__main__:...`。
- 当时没有完整使用 `PYTHONJITAUTO=8`、`__main__:*` jitlist 和 wildcard 环境变量。
- 部分运行使用了 `CINDERX_COMPILE_AFTER` / `cinderx.jit.auto()`，和 PR72 穿刺时的 autojit 触发窗口不同。

修正为直接 `exec()` benchmark 源码，并显式设置 `{"__name__": "__main__"}` 后，本地也复现了错误优化。

## 不是 TO_BOOL_NONE 的锅

这次错误优化的主因不是 `TO_BOOL_NONE`。

实验中去掉 `TO_BOOL_NONE` 后，错误 speedup 仍然存在；真正决定结果的是 `TO_BOOL_BOOL` 把 truthy 非 bool 对象误判成 false。进一步去掉或修正 `TO_BOOL_BOOL` 后，时间和结果会回到正常形态。

条件跳转里的 `PrimitiveBoxBool` fast path 也不是这次 false-positive 的根因。它只是在已经正确产生 `CBool` 的情况下避免冗余单例比较，不能替代 `TO_BOOL_BOOL` 的 exact-bool guard。

## 正确实现要求

安全的 `TO_BOOL_BOOL` lowering 必须让 exact-bool 类型约束真实参与后续使用：

- 要么消费 `GuardType` 的结果。
- 要么在继续使用原 operand 时显式发 `UseType`，保留类型依赖。
- miss path 必须能回到正确 Python truthiness 语义，而不是继续走单例比较。

同时，测试不能只测 hit path。至少要覆盖：

```python
f(True)      # hit, true
f(False)     # hit, false
f(1)         # miss, truthy int
f(0)         # miss, falsy int
f([1])       # miss, truthy object
f([])        # miss, falsy object
f(object())  # miss, truthy object
```

对 `TO_BOOL_INT`、`TO_BOOL_LIST`、`TO_BOOL_STR` 也一样：hit path 要证明 specialized opcode 被保留，miss path 要证明 fallback 语义正确。

## 性能验证 Checklist

以后遇到 JIT benchmark 大幅加速，尤其是控制流相关优化，先做这些检查，再相信 pyperf 数字：

1. 确认 JIT 真的按预期启用：`PYTHONJITAUTO`、jitlist、wildcard、module fullname 都要对齐。
2. 确认 benchmark 输出完全一致：不仅看 pyperf 时间，还要看 result、全局计数器、关键 side effect。
3. dump HIR：检查 guard 是否还在，guard 结果是否被消费，是否出现错误的 singleton compare。
4. 对 specialized opcode 写 miss 测试：warmup 一种类型，编译后传入相邻但语义不同的类型。
5. 对比 deopt/runtime stats：速度变快但 deopt 消失，可能是有效优化；速度变快且路径计数减少，通常要先怀疑语义变了。
6. 对 ARM/Kunpeng 的大幅收益保持怀疑：目标机器能放大真实优化，也能放大错误路径剪枝。

## 结论

PR72 的 `go` 加速是一个典型 false-positive：错误的 `TO_BOOL_BOOL` lowering 让 truthy 非 bool 对象变成 false，减少了搜索路径和模拟次数，因此 benchmark 变快。

这次反例的核心经验是：JIT 优化必须先证明语义不变，再看性能。只要 result、路径计数或关键 side effect 发生变化，性能数字就不能作为优化收益。

后续已基于这个结论重新实现安全版本：

- [TO_BOOL 分支融合优化](https://github.com/Cookie4Cat/cinderx/wiki/JIT-TO_BOOL-Branch-Fusion)
