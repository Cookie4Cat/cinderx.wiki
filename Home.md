## 分支说明
### [codex/runtime-tests-cmake](https://github.com/Cookie4Cat/cinderx/tree/codex/runtime-tests-cmake)
用来在 GCC14.2 + CMake 下面跑通 RuntimeTests
### [codex/attr-instance-value-fast-path](https://github.com/Cookie4Cat/cinderx/tree/codex/attr-instance-value-fast-path)
CPython 3.14 已经会把一部分热点实例属性访问特化成 LOAD_ATTR_INSTANCE_VALUE 和 STORE_ATTR_INSTANCE_VALUE，但之前 CinderX 在字节码进入 HIR 前把这类 specialization 抹平了，导致 JIT 仍然走通用 attribute runtime 路径。这个改动把这两类 specialized opcode 保留下来，在 HIR lowering 时改写成专门的 runtime helper，并复用 3.14 inline cache 里已有的 type_version 和 offset 信息。

新的 fast path 会检查 tp_version_tag、Py_TPFLAGS_INLINE_VALUES、tp_dictoffset < 0、inline values valid，store 路径还会额外要求没有 managed dict；任一条件不满足时，直接回退到 PyObject_GetAttr() / PyObject_SetAttr()，所以语义保持保守。效果上，这让 richards、deltablue 这类对象字段访问密集的 workload 明显受益，也补上了 CinderX 对 CPython 3.14 attribute specialization 的一块缺失利用。

这次还补了三层验证：
Python 语义测试，确认 load/store 和类版本变化后的 fallback 语义正确；
HIR 测试，确认 specialized bytecode 确实 lowering 成 helper call，而不是回到普通 LoadAttr/StoreAttr；
RuntimeTests，直接用真实 3.14 inline-cache 元数据验证 fast path 和 fallback 行为。