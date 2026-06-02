# JIT Optimization Correctness Contract

这页是给单个 JIT 优化 PR 使用的轻量 checklist。

它不是一次性写完的完整规范，而是 living document：先覆盖当前已经反复遇到的 bytecode / specialized opcode / HIR guard / deopt 风险；后续 review 新类型优化时，再把 LIR、codegen、runtime helper、refcount等经验回填进来。

## 怎么使用

每个优化 PR 不需要把下面所有项都写成长文，但需要能回答：

- 这次优化依赖哪些 Python 语义前提
- 哪些前提被 guard、verifier 或 helper contract 保护
- 前提失效时如何 fallback / deopt / 回到解释器语义
- 哪些正例、负例和端到端测试证明这条路径没有改坏语义

如果某一项不适用，最好显式写一句“不适用，因为……”。这比让 reviewer 猜测更安全。

## Contract Template

```text
Optimization:
Affected stages:
Python semantic source:
Fast-path assumptions:
Guards / checks that protect those assumptions:
Guard failure behavior:
May-raise points:
Exception-table / protected-region behavior:
Side effects / memory dependencies:
FrameState / deopt requirements:
Refcount considerations:
Version-specific differences:
Required tests:
Known non-goals:
```

`Exception-table / protected-region behavior` 用来记录 CPython 3.14 zero-cost exception table 相关风险。只要优化消费 adaptive / specialized opcode，并且 fast path、guard miss 或 helper fallback 可能抛异常，就要说明该 opcode 位于 `try` / `except` / `finally` / `with` protected region 时是否仍保持 same-frame handler 语义；如果不能证明，就应说明为什么该 lowering 在 protected region 中禁用或回退到 generic lowering。

## Evidence Levels

### P0 - 必须有

- JIT on / off 的返回值等价
- 异常类型和异常时机等价
- fast path 正例
- guard miss / fallback 负例
- 目标函数确实被 JIT 编译
- 如果依赖 adaptive / specialized opcode，证明目标 opcode 确实被触发

### P1 - 强烈建议

- HIR shape 或 opcode count 证据
- deopt / FrameState 覆盖
- may-raise helper 的异常传播测试
- may-raise helper 位于当前 frame `try` / `except` / `finally` / `with` protected region 内时的 same-frame handler 测试
- refcount-sensitive path 覆盖（仅当改动触到引用所有权、refcount insertion、helper 异常边、deopt live refs 等风险）
- specialized opcode enabled / disabled 等价

### P2 - 按风险追加

- stress / randomized / property inputs（新增或放宽 fast path 时至少选一组）
- instrumentation / monitoring 交互

P2 不是每个 PR 都要跑；当优化触到对应风险时才升级为必要证据。

## Refcount-sensitive Trigger

`Refcount considerations` 不是每个 PR 都要展开。普通 opcode routing、纯 metadata 说明、无 ownership 变化的测试补充，可以写“不适用，因为没有改变 borrowed / owned 关系、refcount insertion 输入形状、helper call 顺序或 deopt live refs”。

如果 PR 触到下面任一项，就进入 refcount-sensitive 路径，并从 Stage 2 / Stage 5 的测试模板里选择适用证据：

- 改变 `Borrowed/Owned` 关系
- 改变 `refcount insertion` 能看到的 HIR 形状
- 新增、删除或重排 `may-raise` helper / runtime call
- 改变 incref / decref lowering、fast path 或 fallback
- 改变 container mutation / attribute store / element replacement 的所有权转移
- 让 deopt 点之前存在 live owned refs
- 优化 immortal object 的 incref / decref skip path

refcount-sensitive PR 不要求机械覆盖所有模式，但 `Required tests` 里必须说明选择了哪些模式，以及为什么足够覆盖本次风险。immortal object 路径最好配一个 mortal sentinel object 路径，避免 immortal no-op 掩盖 owned / borrowed 错误。

## Negative Test Matrix

写负例时优先从下面挑和优化相关的维度：

- exact type -> subclass
- builtin operation -> custom dunder
- expected primitive/index type -> bool / huge int / custom `__index__`
- in-bounds -> out-of-bounds / empty container / negative boundary
- normal return -> exception path
- stable object -> mutated object
- pure-looking operation -> side-effecting operation
- monomorphic input -> changed runtime input type
- JIT on -> JIT off equivalence
- specialized opcode enabled -> disabled equivalence
- trusted structural operand -> structurally-invalid operand（缓存偏移落在对象头部内而非实例 slot 区、缓存指针 stale / borrowed；区别于 “guard miss -> fallback”，这里前提看似成立但原始操作数结构非法）
- unprotected opcode -> opcode inside `co_exceptiontable` protected range
- helper-raised exception escapes caller -> same-frame `try` / `except` catches it
- outer `hasattr` / `getattr` sees exception -> same-frame property getter catches exception internally

负例的目的不是让 fast path 继续命中，而是证明前提不成立时不会错误套用 fast path。

## Worked Failure Mode: folded helper escapes same-frame handler

这是示例，不是完整规范。

```python
def caught_flip(perm, k):
    try:
        perm[: k + 1] = perm[k::-1]
    except ValueError:
        return "caught"
    return perm
```

风险模式：

- 原始 bytecode 中，`__setitem__` / `STORE_SLICE` 抛出的 `ValueError` 位于当前 frame 的 `try` protected range 内
- JIT 将多条切片相关 bytecode 折叠为一个 runtime helper，例如 `CallStatic + CheckNeg`
- helper 确实抛出了正确异常，但新的 may-raise 点没有绑定到原 bytecode 的 protected range / FrameState
- 结果是解释器返回 `"caught"`，JIT 让异常逃出当前函数

Required tests:

- JIT off / interpreter 路径返回 `"caught"`
- JIT on 路径也返回 `"caught"`
- HIR shape 或 opcode count 证明 fast path 确实命中，例如出现目标 `CallStatic`，而不是退回 `BuildSlice` / `StoreSubscr`
- 对应 helper fallback 的异常类型、side effect 顺序和 same-frame handler 行为都与解释器一致

Review rule:

如果 folding、helper 替换或 specialized-opcode lowering 新增、删除、移动或合并了 may-raise 点，review 不能只问“异常类型是否一样”。还必须确认该 may-raise 点沿着原 bytecode 的 exception edge 传播；证明不了时，protected region 内应禁用 fast path 或回退 generic lowering。

## Worked Failure Mode: 编译期信任 adaptive cache 原始操作数

这是示例，不是完整规范。两个都是真实回归（test_ordered_dict / test_zipimport），共同根因：JIT 在 build HIR 时直接信任了 CPython adaptive inline cache 的原始操作数，而不是只信任它代表的、由运行时 guard 兜底的语义前提。

注意这类 bug 和本页其它失败模式不同：它不是“输出代码语义和 CPython 不等价”，而是 JIT 编译器自身在消费不可信 cache 输入时出错（编译期解引用失效指针，或按非法偏移读内存）。运行时 guard 可能完全正确，bug 仍然存在。

### Case 1 - 编译期解引用缓存的 borrowed descriptor（LOAD_ATTR_METHOD_WITH_VALUES）

风险模式：

- HIR lowering 把 inline cache 里缓存的 descriptor 指针定型成编译期常量，例如 `Type::fromObject(cached_descr)`
- `Type::fromObject` 会解引用该指针（读 `ob_type` / refcount）来构造 object-spec
- 但这个 descriptor 是 borrowed 的，其有效性只有运行时 helper 校验完 `type_version` / `keys_version` / descriptor 之后才成立
- 结果：guard 还没运行，编译期就解引用了一个可能 stale / 已失效的 `PyObject*`

如何被发现（实测复现）：

- 真实失败用例：`test.test_ordered_dict` 的 `CPythonOrderedDictTests.test_issue119004_change_size_by_delete_key`（CPython 标准库 `test/test_ordered_dict.py`）
- 症状是编译期崩溃，不是输出不对。触发链：比较两个 OrderedDict 进入 `odict_richcompare` → 比较 key 时调 `Key.__eq__()` → `__eq__` 里的 `self.side_effect()` 是一次方法 load，被 3.14 adaptive interpreter quicken 成 `LOAD_ATTR_METHOD_WITH_VALUES`；JIT 编译这个 `__eq__` 时进入 `emitLoadAttr` 对应分支，对 cache 里的 descr 调 `Type::fromObject` 解引用 → 崩
- destabilize 的根源是 reentrancy：测试类 `_TriggerSideEffectOnEqual` 的 `__eq__` 在比较中途制造 side effect（`del dict1[TODEL]`，即 CPython issue119004 的“比较时改容器大小”场景），使被编译函数的 inline cache descriptor 处于 borrowed / 不稳定状态——这正是“编译期不可解引用 cache 内容”的现实理由
- 同样要靠 adaptive-aware（specialized opcodes + attr caches 同时开、跑到特化态）才会暴露，普通 `unittest` 不复现。门禁侧见 [Test Gate - adaptive-aware 必须真正打开 specialization 链](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Test-Gate-Strategy)

崩溃 native 栈（自上而下），可作为这类 bug 的识别指纹：

```text
PyType_IsSubtype
jit::hir::Type::fromTypeImpl
jit::hir::Type::fromObject
jit::hir::HIRBuilder::emitLoadAttr
...
JITRT_CallFunctionEx
PyObject_RichCompare
odict_richcompare
```

修复方向：

- 缓存指针在编译期当作不透明裸指针常量搬运（`Type::fromCPtr(...)`），原样传给 helper，由 helper 在运行时 guard 全通过后再解引用
- 不在 build HIR 期间对它做任何 `Py_TYPE` / 定型 / refcount 读取

Required tests:

- HIR 测试断言 helper 的 descriptor 参数来自 `LoadConst`，且其类型是 `CPtr[...]` 而非 object-spec 常量（即证明编译期没有定型解引用）
- fast path 命中正例，加 descriptor / version 不匹配的 fallback 负例

### Case 2 - 缓存偏移落在对象头部内被当成实例字段偏移（LOAD_ATTR_SLOT）

风险模式：

- fast path 把 “specialized_opcode == LOAD_ATTR_SLOT” 直接等价于 “可以按缓存的 `attrCacheIndex()` 发一条 `LoadField`”，原代码默认这个 index 一定是实例 slot 字段偏移
- 但 CPython 3.14 下，某些被 quicken 成 LOAD_ATTR_SLOT 的属性（如 `obj.__class__`）缓存的 index 可能是 `0` 这种对象头部 offset，根本不是合法的实例字段偏移
- 结果：`LoadField(receiver, attrCacheIndex(), ...)` 从对象头读了错数据；type-version guard 照过（类型确实没错），结果 guard 也只校验读出来的是否有效对象，都发现不了偏移本身用错了这件事

如何被发现（实测复现）：

- 端到端症状不是崩溃，而是逻辑被悄悄读错：`test.test_zipimport` 的 `CompressedZipImportTestCase.testPackageExplicitDirectories`（CPython 标准库 `test/test_zipimport.py`）。该用例把一个带显式目录项的 zip（`a/`、`a/b/`、`a/b/c/` 加各级 `__init__.py`）加到 `sys.path`，再 `importlib.import_module('a.b')`；本应从 zip 成功导入子包，实际报 `ModuleNotFoundError: No module named 'a.b'`——importlib / zipimport 路径中某次 attribute 访问被 quicken 成 header-offset 的 LOAD_ATTR_SLOT，JIT 把对象头当实例字段读，污染了导入状态
- 复现条件高度收敛，必须同时满足：`lib_test_runner` dispatcher + `frame-eval-adaptive-aware` + `--adaptive-compile-after 24` + `PYTHONJITSPECIALIZEDOPCODES=1` + `PYTHONJITATTRCACHES=1`，单 worker（cp3142 aarch64 daily build）
- 普通 `unittest` 跑该用例通过；单独关掉 specialized opcodes 或 attr caches 也通过——任一条件不满足，这个 bug 整条消失
- 这正是它能绕过门禁的原因：只有 adaptive 链真正跑到特化态、且 attr cache 路径被走到时才暴露。门禁侧的对策见 [Test Gate - adaptive-aware 必须真正打开 specialization 链](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Test-Gate-Strategy)

修复方向：

- 收紧 fast path 前提：只有 `attrCacheIndex() >= sizeof(PyObject)`（确实越过对象头、落在实例字段区）才允许 lowering 到 `LoadField`
- 否则 break 回退 generic LOAD_ATTR / LOAD_METHOD 路径

Required tests:

- 负例：构造一个被 quicken 成 LOAD_ATTR_SLOT、但偏移落在头部内的属性访问（如带 `__slots__` 的类上读 `obj.__class__`），先断言目标 specialized opcode 确实被触发，再断言 buildHIR 后 `LoadField == 0`、回退到 `LoadAttr`（不生成不安全的 `LoadField`）

Review rule:

消费 specialized opcode 时，不能把 “opcode 命中” 直接当成 “可以信任 cache 里的原始操作数”。逐字段问：这个操作数（指针 / 偏移）编译期可信吗？它的有效性是静态结构保证，还是只有运行时 guard 才成立？后者一律按不透明值搬运或先做范围校验，证明不了就回退 generic lowering。对应 intake 层规则见 [Stage 1 - inline cache 操作数是不可信输入](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Correctness-Stage-1-Bytecode-Builder-Preload)。

## Randomized / Property / Metamorphic Tests

这层不是全量 fuzz 要求。只有当 PR 新增 / 放宽 fast path、消费 specialized opcode，或改变 guard / fallback 边界时，才至少选择一组轻量 randomized / property / metamorphic test。

目标是比较同一输入族在 `JIT on/off`、`specialized/unspecialized`、`fast/fallback` 下行为等价，并覆盖组合态而不是只覆盖单点例子。

可选模板：

- list / int subscript：`[-len-2, len+2]` 附近随机 index、`bool` vs `int` subclass、抛异常前有 side effect 的 `__index__`、guard 和 load 之间通过 callback mutation 改 list
- attr / method：type version change、instance dict appears / disappears、descriptor mutates global state、subclass `__getattribute__` boundary
- numeric：int / float / bool mixing、overflow boundary、custom `__radd__` / `__sub__` / `__rsub__`

如果只选择其中一组，`Required tests` 里说明它对应的 fast path 风险；不需要为无关 fast path 补齐所有模板。

## Adaptive / Specialized Opcode Notes

当 PR 消费 CPython adaptive / specialized opcode 时，contract 里至少要写清：

- base opcode 是什么
- `unspecialize()` 后是否回到正确 base opcode
- inline cache size / stack effect 是否仍按 base opcode 正确解释
- oparg 语义是否和 base opcode 一致
- CPython specialization predicate 是什么
- JIT guard 是等价、收窄、还是放宽了这个 predicate
- JIT 不支持某个 specialized opcode 时是否安全 fallback

## Worked Example: `BINARY_OP_SUBSCR_LIST_INT`

这是示例，不是完整规范。

```text
Optimization:
  Consume CPython 3.14 BINARY_OP_SUBSCR_LIST_INT and emit list/int guards.

Python semantic source:
  list.__getitem__ with Python index semantics.

CPython specialization predicate:
  exact list + exact int + non-negative compact int + in-bounds index.

JIT guard:
  exact list + exact int.

Remaining semantics:
  negative index, out-of-bounds index, and huge int must still behave like Python.
  If HIR lowers to IndexUnbox / CheckSequenceBounds / LoadArrayItem, tests must
  prove those instructions preserve Python exception and boundary behavior.

Required negative tests:
  subclass list, bool index, custom __index__, negative index, out-of-bounds,
  huge int, and mutated list contents.
```

The important review question is not just "does the specialized opcode compile?", but "which CPython predicate did the JIT keep, which predicate did it deliberately leave to later HIR/runtime checks, and where is that proven?"
