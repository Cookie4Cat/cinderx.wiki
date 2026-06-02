# JIT Correctness Stage 1 - Bytecode, Builder, and Preload

这页只讨论一个范围：`ARM (aarch64) + CPython 3.14.3 (GIL build) + cinderx` 下，bytecode、builder 和 preload 这一层本身要怎么证明没有把语义改坏。

## 第一原则

`preloader` 是唯一允许执行 Python 代码的地方。

这不是风格建议，而是 Stage 1 的硬规则。任何 builder、opcode 处理、早期推断、profile 消费逻辑，只要会执行 Python 代码，就必须明确归入 preload 语义并受 preload 规则约束。

这条规则来自现有文档：

- `cinderx/Docs/Jit/preloading.md`

后续所有 Stage 1 检查，都围绕这条规则展开。

## 这一层要证明什么

- bytecode 被正确解释
- stack effect 正确
- control flow 和异常边正确
- specialized / adaptive opcode 的输入语义被正确消费
- preload 得到的信息来源正确，而且没有越权承诺

## 这一层最容易出的错

- bytecode offset 错
- 栈平衡错
- specialized opcode 解释错
- preload 把运行时观察结果错当成永久事实
- builder 或早期逻辑绕开 preload，私自执行 Python 代码

## 工程上的证明策略

- 先明确每个 opcode 或 specialized opcode 的语义归属点
- builder 规则写成 `opcode -> HIR pattern`
- preload 的每条推断都说明来源：
  - 静态保证
  - runtime 观察
  - guarded assumption
- 任何靠 preload 获得的前提，都必须能被 guard 保住，或者在失效时回退

## Adaptive / Specialized Opcode Checklist

当改动消费 CPython adaptive / specialized opcode 时，除了普通 bytecode 解释正确性，还要显式回答：

- base opcode 是什么，`unspecialize()` 后是否回到正确语义
- inline cache size / stack effect 是否仍按正确 opcode 解释
- oparg 语义是否和 base opcode 一致
- CPython specialization predicate 是什么
- builder / preload 是否把这个 predicate 当成永久事实
- JIT guard 是等价、收窄，还是放宽了 CPython predicate
- predicate 失效时是 deopt、fallback，还是继续走通用 Python 语义
- 未支持的同族 specialized opcode 是否能安全回到 base opcode，而不是 compile-time 失败

这类改动的测试至少应该包含：目标 specialized opcode 的正例、guard miss 负例、异常边，以及 specialized opcode enabled / disabled 的语义等价。

## inline cache 操作数是不可信输入

adaptive / specialized opcode 的 inline cache 内容（缓存的指针、`type_version` / `keys_version`、slot 偏移 / index）是 CPython 可变的、版本门控的、borrowed 状态。它对 JIT 是不可信输入，不是已经成立的事实。

不可信的原因不止一个：这些值可能是 borrowed / 版本门控、可能结构上根本不是它看起来的东西（如偏移落在对象头），也可能正在被并发或重入改写——编译可以从一个正在改对象的 side-effecting 操作里被同步触发（例如某个 dunder 回调中途修改了容器或类型），此刻读到的 cache 正处于被改写的中途。实例见 [Correctness Contract Case 1](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract)。

消费这些 cache 字段时，必须逐个字段回答：

- 这个字段在编译期的有效性来自哪里：是静态结构保证，还是只有运行时 guard 跑完才成立？
- 凡是有效性只由下游运行时 guard 建立的字段，编译期只能按不透明值搬运：
  - 缓存指针：当作裸指针常量（`CPtr`）原样传给 helper，禁止编译期解引用（不许 `Py_TYPE` / 定型 / 读 refcount / 读字段）
  - 缓存偏移 / index：先校验落在合法范围内，禁止未经检查就当成实例字段偏移直接 lowering（例如真正的实例字段必须越过对象头，offset 至少 `sizeof(PyObject)`）
- 校验失败或无法证明合法时，回退 generic lowering，不要在 fast path 里继续用这个原始操作数。

一句话：cache 代表的语义前提由运行时 guard 负责；cache 本身的原始操作数由 intake 这一层负责校验。两件事不能互相顶替。

具体反面案例见 [JIT Optimization Correctness Contract](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Optimization-Correctness-Contract) 的 “Worked Failure Mode: 编译期信任 adaptive cache 原始操作数”。

## 机器检查

- bytecode offset 和 stack effect 检查
- builder 产物的 CFG 基本合法性检查
- preload 信息来源检查
- 审查“是否执行 Python 代码”这一条是否仍只发生在 preload

## 测试和现有设施

这层默认保持并扩展现有设施：

- bytecode 相关测试
- `cinderx/RuntimeTests/hir_tests`
- `cinderx/TestScripts/update_hir_expected.py`

最低测试要求：

- bytecode 正例和负例
- builder/HIR 文本测试
- preload 正例和负例
- adaptive / specialized opcode 定向测试
- 异常边和控制流测试

## 额外注意

Stage 1 是后续各层的语义入口。如果这里把事实来源写错，后面 HIR、LIR、codegen 再严都只能在错误前提上继续推理。
