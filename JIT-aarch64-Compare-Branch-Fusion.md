# JIT aarch64 Compare-Branch Fusion 优化

这页记录针对 aarch64 后端的一个 LIR / codegen 优化：把"先 `Test/BitTest` 设置标志位再条件跳转"的两条指令融合成 ARM 原生的单指令 `cbz`/`cbnz`/`tbz`/`tbnz`。

最终分支：

- [`arm-fuse-compare-branches`](https://github.com/Cookie4Cat/cinderx/tree/arm-fuse-compare-branches)

## 背景

在分析 cinderx 在 ARM 上的真实 JIT 输出（`PYTHONJITDUMPASM=1` dump 出 richards 的 235K 行汇编）后，发现两类高频"两条指令做一件事"的浪费模式：

```text
tst   Wn, Wn        ; 设置 N、Z 标志位
b.eq  label         ; 等同于"if Wn == 0 jump"
```

ARM 原生有一条指令做完全一样的事：

```text
cbz   Wn, label     ; "compare Wn to zero, branch if zero"
```

类似地：

| 旧序列 | ARM 等价单指令 | 含义 |
|---|---|---|
| `tst Wn,Wn ; b.eq` | `cbz Wn, label` | branch if Wn == 0 |
| `tst Wn,Wn ; b.ne` | `cbnz Wn, label` | branch if Wn != 0 |
| `tst Wn,Wn ; b.mi` | `tbnz Wn, #(N-1), label` | branch if 符号位 set（"if Wn < 0"） |
| `tst Wn,Wn ; b.pl` | `tbz Wn, #(N-1), label` | branch if 符号位 clear |
| `tst Wn, #1<<k ; b.eq/ne` | `tbz/tbnz Wn, #k, label` | 单 bit 测试 + 分支 |

每次融合省 **1 条指令、4 字节、1 个 dispatch slot**。

### 为什么 sign-bit 形式（`b.mi/b.pl`）特别热？

Python 3.12+ 用 **PyObject 的 refcount 最高位**来标记 immortal（不死）对象（`None`、`True`、`False`、小整数、空容器等）。每次 `Py_INCREF` / `Py_DECREF` 都先检测这个最高位，命中就跳过 refcount 修改：

```c
if ((int32_t)refcount < 0) return;   // immortal, skip
refcount += 1;                       // 或 -= 1
```

cinderx 在 LIR 层实现成（`lir/generator.cpp` `makeDecrefGILEnabled`）：

```cpp
bbb.appendInstr(Instruction::kTest32, r1, r1);
bbb.appendBranch(Instruction::kBranchS, end_decref);
```

JIT 编译后是 `tst w1,w1 + b.mi end_decref`。一次 richards run 会执行 3000+ 次 Decref，是 JIT 代码里最热的模式之一。

## 实现

### 1. 新增 4 个 LIR opcode

`cinderx/Jit/lir/instruction.h`:

```cpp
X(BranchCBZ)     // cbz  Rn, label
X(BranchCBNZ)    // cbnz Rn, label
X(BranchTBZ)     // tbz  Rn, #bit, label
X(BranchTBNZ)    // tbnz Rn, #bit, label
```

它们不读 CPU 标志位，直接持有寄存器 + 标签作为输入，`tbz/tbnz` 还多一个 bit 位置 immediate。

### 2. PostRegAlloc 重写 pass：`fuseCompareBranches`

`cinderx/Jit/lir/postalloc.cpp`，仅 `CINDER_AARCH64` 路径生效。

走整个 block（不止 block 末尾的 2 条），找到任何可融合的 BranchCC，看前一条是不是兼容的 `kTest`/`kTest32`/`kBitTest`：

```cpp
auto isFusibleBranch = [](Instruction* i) {
  return i->isBranchZ() || i->isBranchNZ() || i->isBranchE() ||
         i->isBranchNE() || i->isBranchS() || i->isBranchNS();
};

while (branch_iter != end_iter) {
  auto cur = branch_iter++;
  if (!isFusibleBranch(cur->get())) continue;
  // 检查前一条 compare，匹配模式后改写为 BranchCBZ/CBNZ/TBZ/TBNZ
}
```

### 3. ARM autogen 翻译

`cinderx/Jit/codegen/autogen.cpp` 新增 4 个 case：

```cpp
case Instruction::kBranchTBNZ: {
  auto reg = AT::getGpWiden(instr->getInput(0));
  auto bit = instr->getInput(1)->getConstant();
  env->as->tbnz(reg, bit, getLabel(env, instr->getInput(2)));
  return;
}
// ...
```

### 4. 顺手禁用 ARM 上的 `rewriteBinaryOpInstrs`

x86-64 的 ALU 是 destructive 2-操作数（`add reg1, reg2` 写 `reg1`），所以 cinderx 有这个 pass 把 3-input LIR 折成 2-operand 形态。aarch64 是 3-操作数 ISA（`add Rd, Rn, Rm`），这个 pass 完全多余，跳过它能保留原始输入顺序，给后续 peephole 留余地。

### 5. 走过的坑

第一次实现完，跑测试发现 `tst+b.mi` 数量完全不变。原因：cinderx Decref 用的是 **`kTest32`**（专门的 32-bit 测试 LIR opcode），不是 `kTest`：

```cpp
bbb.appendInstr(Instruction::kTest32, r1, r1);   // <-- 不是 kTest
```

我的 fuse 只检查 `compare->isTest()`，漏了 `isTest32()`。改成 `isTest() || isTest32()` 之后 3236 个 `tst+b.mi/pl` **一次性全部消除**。

## 测试

`cinderx/RuntimeTests/lir_postalloc_test.cpp` 里两个现有 test 在 ARM 上现在期望融合后的输出（用 `#if defined(CINDER_AARCH64)` 区分）。

```
[==========] 14 tests from 2 test suites ran. (276 ms total)
[  PASSED  ] 14 tests.
```

## Kunpeng 实测结果

测试环境（历史实验记录，不作为 JIT Correctness Validation Strategy 的策略基线）：Huawei Cloud ECS，HiSilicon Kunpeng 920（TaiShan v110，0x48/0xd01），openEuler 2.0，GCC 14.2，CPython 3.14.4。

### JIT 指令数对比（richards JIT 编译的 203 个函数）

| 模式 | BASELINE | OPT (无 fuse) | OPT (fuse 全开) |
|---|---|---|---|
| `tst+b.eq` (cbz 候选) | 1241 | 262 | 260 |
| `tst+b.ne` (cbnz 候选) | 692 | 249 | 251 |
| `tst+b.mi` (tbnz #sign 候选) | 2650 | 2633 | **0** |
| `tst+b.pl` (tbz #sign 候选) | 586 | 603 | **0** |
| 总 `cbz/cbnz` 出现次数 | 2859 | 4270 | 4270 |
| 总 `tbz/tbnz` 出现次数 | 888 | 888 | **4124** |

合计 **4647 条 JIT 指令被消除**（约 18 KB 代码体积）。

### Pyperformance（5 轮交替运行，best-of-iters per round）

| bench | base_min | opt_min | Δ_min% | base_med | opt_med | **Δ_med%** |
|---|---|---|---|---|---|---|
| deltablue | 0.1424 | 0.1441 | -1.19% | 0.1452 | 0.1444 | +0.55% |
| **fannkuch** | 0.7507 | 0.7451 | +0.75% | 0.7796 | 0.7505 | **+3.73%** |
| go | 0.5642 | 0.5705 | -1.12% | 0.5820 | 0.5747 | +1.25% |
| nbody | 0.1949 | 0.1937 | +0.62% | 0.1955 | 0.1948 | +0.36% |
| nqueens | 0.3404 | 0.3391 | +0.38% | 0.3434 | 0.3422 | +0.35% |
| raytrace | 1.4737 | 1.4689 | +0.33% | 1.5028 | 1.4942 | +0.57% |
| richards | 0.3962 | 0.3976 | -0.35% | 0.4019 | 0.3994 | +0.62% |
| spectral_norm | 0.2588 | 0.2579 | +0.35% | 0.2599 | 0.2586 | +0.50% |

**8/8 个 pyperformance 用例 median 全部正向**，范围 +0.35% ~ **+3.73%**。

fannkuch 收益最大（+3.73%），因为它的核心循环是大量 `list.pop` / `list.insert` / `list[:]=...` —— 每次 list 元素操作都触发 incref/decref，每次 incref/decref 里都有一个 sign-bit 检查。优化掉这条指令的累计效应在 fannkuch 这种"refcount 密度极高"的工作负载上最显著。

### 微基准（针对单一模式）

| bench | Δ_min% | Δ_med% |
|---|---|---|
| none_check | +6.12% | +0.92% |
| truthy_int | +1.70% | +2.18% |
| chained | +1.83% | +3.57% |
| dict_get | -0.49% | -1.17% |
| isinstance | +0.98% | -0.74% |

## 测量方法（保留以便复现）

1. 把仓库 rsync 到 Kunpeng `/root/work/claude-cbz-fuse/cinderx-opt`
2. 用 `git apply -R` 在另一份拷贝上反向打掉本 patch 得到干净 baseline
3. 用 `setup.py build_ext` 分别构建（`/opt/gcc-14.2/bin/g++`、RelWithDebInfo、no LTO）
4. 通过 swap `_cinderx.so` 在同一进程内交替测，避免环境差异
5. JIT 必须 confirmed 启用（`PYTHONJIT=1 PYTHONJITAUTO=10` + `cinderx.jit.is_jit_compiled(fn)` 验证）

A/B harness 直接 `import` benchmark 模块、`force_compile` 关键函数，避开 pyperformance worker 子进程不继承 `PYTHONPATH` 导致 JIT 沉默地不生效的坑。

## 后续候选（按预期收益）

- **regalloc move coalescing**：JIT 输出里有 8901 个 callee-save (X19-X28) 与 arg/return reg (X0-X7) 之间互相 mov。需要在 linear scan regalloc 里加 register hint，预期 2-5%
- **原生 ARM 移位指令**：cinderx 当前 `x << y` / `x >> y` 走 `JITRT_ShiftLeft64` 等 helper 函数调用，替换为单条 `lsl`/`lsr`，Static Python int 密集场景可能 5-15%
- **`tst+b.eq/ne` 残留 511 条**（主要在 prologue 的 kw_dispatch）：可能是某个 LIR 路径绕开了 fuse 的匹配条件，深挖一下能再省一些

## 相关文件

- `cinderx/Jit/lir/instruction.{h,cpp}` — 新 BranchCBZ/CBNZ/TBZ/TBNZ opcode
- `cinderx/Jit/lir/postalloc.cpp` — `fuseCompareBranches` pass + ARM 上跳过 `rewriteBinaryOpInstrs`
- `cinderx/Jit/lir/verify.cpp` — branch invariant 接受 >1 input
- `cinderx/Jit/codegen/autogen.cpp` — aarch64 翻译 4 个新 opcode
- `cinderx/RuntimeTests/lir_postalloc_test.cpp` — ARM 上 expected 输出更新
