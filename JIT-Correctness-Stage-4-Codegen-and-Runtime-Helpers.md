# JIT Correctness Stage 4 - Codegen and Runtime Helpers

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，codegen 和 runtime helper 这一层要怎么证明“机器码和 helper 调用没有把上层语义改坏”。

## 这一层要证明什么

- helper 语义正确
- stack alignment 正确
- 参数传递和返回值约定正确
- callee-saved / caller-saved 保存规则正确
- fallback / slow path / exception path 正确

## 这一层最容易出的错

- ABI 错
- stack alignment 错
- helper 返回值或异常行为错
- 条件跳转 / patching 错
- ARM 平台约束处理错
- helper 看起来等价，但异常时机或引用行为不等价

## 工程上的证明策略

- 每个 helper 都写清 contract：
  - 输入
  - 输出
  - 异常行为
  - 引用行为
  - 是否可能执行 Python 代码
- 每个 codegen 模板都写清：
  - 使用哪些寄存器
  - 栈布局
  - 失败分支去哪
  - deopt / fallback 怎么接

Stage 4 也是 chain-of-custody 很重的一层：

- Stage 2 / 3 建立的 metadata
- 到这里开始真正变成机器码和 helper 协议

## AArch64 Backend Contract

这一节是 ARM 后端 codegen / peephole / helper-call 改动的硬约束清单。任何会改机器码形状、寄存器分配、branch 形态、patching 或 frame 布局的改动，都要逐项证明下面的不变量仍然成立。

### SP alignment

- 每个 helper call boundary 都必须满足 `SP % 16 == 0`
- 每个以 `SP` 作为 base register 的 load/store 点都必须满足 `SP % 16 == 0`
- prologue / epilogue / spill / outgoing-arg area 调整栈指针时，只能通过保持 16-byte alignment 的 frame size 和 slot layout 完成
- 任何临时 stack scratch 区都必须写清生命周期，不能跨 helper call、deopt、exception edge 隐式存活

### Register convention

- `X0-X7` 只按 AAPCS64 参数 / 返回寄存器使用；helper call 前必须完成参数布置，helper call 后不能假设其中旧值仍然存活
- `X19-X29` 和 `SP` 必须按 callee-saved 处理；如果 JIT frame 使用其中任一寄存器保存 runtime state，prologue / epilogue / deopt exit 必须一致保存和恢复
- `X29` 是 frame pointer，`X30` 是 link register；不能把它们当普通 scratch register 使用
- `X16/X17` 是 `IP0/IP1`，可能被 veneer / PLT / call sequence 当 scratch 使用；不能让 live value 跨 call、long branch thunk 或外部跳转依赖它们
- `X18` policy 必须显式：默认不分配、不依赖；如果某个平台决定把它作为 caller-saved temp，必须在 backend policy、register allocator allowlist 和对应测试里同时声明
- FP/SIMD register 如果用于 helper 参数、返回值或临时值，必须单独声明 `V0-V7` 参数 / 返回和 `V8-V15` callee-saved 规则；未声明前不要让通用 peephole 假设它们可自由使用

### NZCV flags

- 每个会定义 flags 的 LIR / machine instruction 必须在模板里标注，例如 `cmp`、`subs`、`adds`、`ands`、`tst`
- 每个消费 flags 的指令必须有明确的 producer，例如 `b.cond`、`csel`、`csinc`、`ccmp`
- peephole 不能在 flags producer 和 consumer 之间插入会 clobber flags 的指令或 helper call
- helper call、external call、deopt exit、fallback edge 后不能假设 NZCV 仍然 live
- 如果把 `cmp/tst + b.cond` 改写成 `cbz/cbnz/tbz/tbnz`，必须证明后续 fallthrough 不再消费原来的 NZCV

### W/X width

- Python object pointer、tagged value、frame pointer、runtime pointer 和 size/offset pointer arithmetic 一律使用 `X` register 宽度
- `W` register 写入会清零对应 `X` register 的高 32 bit；只有在 contract 明确需要 zero-extension 时才能依赖这个行为
- 需要 sign-extension 的路径必须显式使用 `sxtw` / signed load / signed compare 等形式，不能把 `W` write 的 zero-extension 当成 signed value
- 32-bit int fast path 和 pointer/tagged-value path 之间必须有清晰边界；peephole 不能把 `W` 结果误接到 object pointer 或 PyObject* 语义上

### Branch range

- `B.cond`、`CBZ`、`CBNZ` 的直接跳转范围按约 `+/-1 MiB` 处理
- `TBZ`、`TBNZ` 的直接跳转范围按约 `+/-32 KiB` 处理
- `B` / `BL` 的直接跳转范围按约 `+/-128 MiB` 处理
- 任何把一种 branch 形态替换成另一种形态的 peephole，都必须重新检查 range；不能因为原 branch 可达就默认新 branch 也可达
- 超出范围时必须走明确的 long-branch thunk / fallback thunk / out-of-line slow path 策略，不能静默截断 offset

### Code patching

- patch target 必须是 4-byte instruction aligned，不能写半条指令或跨指令 patch
- 修改可执行代码后必须完成对应平台要求的 data cache clean / instruction cache invalidate / instruction synchronization
- relocation、literal pool、inline cache slot 和 patch site 的距离约束必须在 codegen metadata 中可检查
- patching 过程不能让其他线程看到 partially patched instruction sequence；如果需要多指令 patch，必须有 safepoint、stop-the-world 或等价的原子切换策略
- patch 前后反汇编形态必须能回到 metadata：patch site、target、fallback、deopt id 都要能对应上

### Unwind / frame

- JIT frame header layout 必须写清固定字段、spill slots、callee-saved 保存区、outgoing call area 和 deopt metadata 的相对位置
- traceback、profiling、deopt、exception propagation 看到的 frame state 必须一致；不能只有 normal return path 正确
- 如果平台或工具链要求 CFI / unwind info，生成的 unwind 信息必须覆盖 prologue、body safepoint、helper call site、deopt exit 和 exception edge
- deopt mapping 必须能从机器码位置回到 Python frame、bytecode offset、stack value、local value 和 refcount ownership
- frame header 或 metadata 格式变化时，Stage 2 / 3 的 metadata producer 和 Stage 5 的 deopt/frame consumer 必须一起更新

## 机器检查

- backend / codegen 检查
- ABI / self-check
- stack alignment assert
- metadata / frame header 一致性检查
- AArch64 register allocator allowlist / denylist 检查，尤其是 `X16/X17/X18/X29/X30`
- flags liveness 检查，覆盖 `cmp/tst + branch` fusion、`cbz/cbnz`、`tbz/tbnz`
- branch range 检查，覆盖 direct branch、out-of-line slow path、long-branch thunk
- patch site 检查，覆盖 instruction alignment、relocation、icache flush 和 metadata 反查

## 最低测试

- backend / codegen tests
- helper 单测
- ARM 执行测试
- 异常 / slow path / fallback 测试
- ARM peephole golden tests，覆盖 flags、W/X width、branch range 和 SP-relative load/store
- frame / unwind / deopt integration tests，覆盖 helper call、异常路径、deopt exit 和 traceback
- `release + debug` 都跑

## 额外注意

Stage 4 的高风险点不是“模板多不多”，而是：

- 一旦 helper contract 写错
- 或者 ABI / metadata 接错
- 上游每一层的正确前提都会在这里一次性失效
