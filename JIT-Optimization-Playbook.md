# JIT Optimization Playbook

这页总结这一轮 `CPython 3.14 + CinderX JIT` 优化里真正沉淀下来的方法论，目标是方便后续继续优化新的 benchmark。

## 1. 先确认真实 benchmark 路径

第一步不是写优化，而是确认测量链路本身可信。

经验上，最容易出错的是：

- `pyperformance` compat venv 里没有真正安装 candidate wheel
- worker 没有真正启用 `cinderx`
- `CPython JIT` baseline 被历史 editable 安装污染

所以正式判断一条优化是否成立时，要优先相信：

- 真实 `pyperformance` worker JSON
- `same-loops`
- 固定 `warmups`
- 明确验证 JIT 已启用

而不是只看 focused benchmark。

## 2. 先做热点归因，再做优化

每接一个新 benchmark，先看 4 类信号：

1. `CPython 3.14` adaptive bytecode 里到底特化成了什么
2. `cinderx.jit.get_function_hir_opcode_counts()`
3. `cinderx.jit.get_and_clear_runtime_stats()`
4. focused `perf record/report` 里的 JIT 热点

实践里，最有用的不是“某个 benchmark 慢”，而是把热点分成下面几类：

- attr / method specialization 没吃到
- global guard 策略不对
- container fast path 没吃到
- tiny method / call glue
- deopt 太多
- object-init / constructor chain
- numeric specialization 太硬，类型漂移时被 deopt 打穿

## 3. 优先选最窄的 hypothesis

一轮只做一个最窄的假设，不要同时改 2 到 3 个方向。

比较稳的切法通常是：

- 保留一个 3.14 specialized opcode
- 给一个热点 builtin / container / attr 形状加一个很窄的 helper
- 调整一个 guard policy
- 新增一个很局部的 HIR pass

这样 A/B 和回退都更清楚。

## 4. 实现上优先“fast path + fallback”

这轮最成功的优化，大都不是大改 JIT 框架，而是：

- 命中稳定快路径时直接走 helper
- 不满足条件时保守 fallback 到通用 Python API

这个模式的好处是：

- 正确性风险可控
- HIR / runtime 改动面小
- benchmark 回退时容易整块撤掉

典型实现落点：

- [`cinderx/Jit/bytecode.cpp`](https://github.com/Cookie4Cat/cinderx/blob/codex/attr-instance-value-fast-path/cinderx/Jit/bytecode.cpp)
- [`cinderx/Jit/hir/builder.cpp`](https://github.com/Cookie4Cat/cinderx/blob/codex/attr-instance-value-fast-path/cinderx/Jit/hir/builder.cpp)
- [`cinderx/Jit/jit_rt.cpp`](https://github.com/Cookie4Cat/cinderx/blob/codex/attr-instance-value-fast-path/cinderx/Jit/jit_rt.cpp)
- [`cinderx/Jit/jit_rt.h`](https://github.com/Cookie4Cat/cinderx/blob/codex/attr-instance-value-fast-path/cinderx/Jit/jit_rt.h)

## 5. 三层验证要固定补齐

这套模板被证明非常好用：

### Python 语义测试
验证 fast path 命中时结果正确，fallback 时语义不变。

例子：
- [`cinderx/PythonLib/test_cinderx/test_jit_specialization.py`](https://github.com/Cookie4Cat/cinderx/blob/codex/meteor-contest-fastpaths/cinderx/PythonLib/test_cinderx/test_jit_specialization.py)

### HIR lowering 测试
验证 specialized opcode 真的被接进 CinderX，而不是又掉回 generic path。

例子：
- [`cinderx/RuntimeTests/hir_test.cpp`](https://github.com/Cookie4Cat/cinderx/blob/codex/meteor-contest-fastpaths/cinderx/RuntimeTests/hir_test.cpp)

### Runtime/helper focused 测试
验证 fast path / fallback / edge cases 都正确。

例子：
- [`cinderx/RuntimeTests/backend_test.cpp`](https://github.com/Cookie4Cat/cinderx/blob/codex/meteor-contest-fastpaths/cinderx/RuntimeTests/backend_test.cpp)

## 6. 先看真实收益，再决定保留

当前这轮优化里，一个 patch 会被保留，通常要同时满足：

- 主 benchmark 在真实 worker 上有稳定正收益
- 至少 1 到 3 个 guardrail benchmark 没有明显回退
- focused / HIR / runtime stats 能解释收益来源
- 不引入新的 crash

几个实际被保留下来的方向：

- [`LOAD_ATTR_INSTANCE_VALUE / STORE_ATTR_INSTANCE_VALUE`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-LOAD_ATTR_INSTANCE_VALUE)
- [`LOAD_ATTR_METHOD_WITH_VALUES`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-LOAD_ATTR_METHOD_WITH_VALUES)
- [`对会重绑定的模块全局使用 exact-type guard`](https://github.com/Cookie4Cat/cinderx/wiki/JIT-Rebound-Global-Guards)
- [`BINARY_OP_SUBTRACT_INT` 的窄 fast path](https://github.com/Cookie4Cat/cinderx/wiki/JIT-BINARY_OP_SUBTRACT_INT)
- [`meteor_contest` 的容器 fast path](https://github.com/Cookie4Cat/cinderx/wiki/JIT-METEOR_CONTEST)

## 7. 一些已经验证过的经验

### 7.1 不是所有 3.14 specialization 都应该机械照搬

`CPython 3.14` 的 specialization 很值钱，但不能无脑当成永久真理。

典型例子是数值类 opcode：

- 在 `nbody` 这类 benchmark 里，硬 `GuardType` 很值
- 在 `raytrace` 这种 `int/float` 混用路径里，硬 guard 很容易造成 deopt 风暴

所以有些 specialization 更像 “profile hint”，不是 “失败就必须 deopt”。

### 7.2 attr / method / container specialization 更容易先赚到钱

目前最稳的收益大都来自：

- attr fast path
- method-load fast path
- container subscript / slice fast path

而很多 call-side 改动虽然看起来更直击热点，但更容易：

- focused 赢、真实 worker 输
- 或者收益太小，不值得留

### 7.3 不同 benchmark 的打法真不一样

实践里可以大致这样分：

- `richards / richards_super / go`
  - attr / method / global / constructor / call glue
- `deltablue`
  - global guard / deopt
- `raytrace`
  - 数值 specialization 与类型漂移冲突
- `meteor_contest / hexiom`
  - container + tiny method glue
- `deepcopy`
  - dict/list/container + small call chain

这类“先分类再下手”的思路，能少走很多弯路。

## 8. 常见误区

下面这些情况，后面最好尽量避免：

- 只看 focused benchmark，不看真实 worker
- 一次串很多 benchmark 跑很久，出问题后难定位
- 同时改多个方向，导致 A/B 解释不清
- focused 明显赢，但真实 worker 不赢，还硬留代码
- 为了单一 benchmark 大幅牺牲数值 guardrail

## 9. 后续优化的固定 checklist

如果要继续接新的 benchmark，可以直接按这份 checklist 走：

1. 开一棵干净 worktree
2. 先拿真实 worker baseline
3. 看 adaptive bytecode
4. 看 compiled functions / HIR counts / runtime stats
5. focused `perf` 只看 JIT 符号
6. 选一个最窄 hypothesis
7. 优先 helper + fallback
8. 补 Python / HIR / runtime 三层测试
9. ARM 上先编 wheel
10. 跑主 benchmark + 1 到 3 个 guardrail
11. 不值就撤，值了再整理分支 / commit / wiki

## 10. Benchmark Tooling

这一轮优化里，还沉淀了两类很实用的 ARM benchmark 工具：

- `build/arm/remote_pyperf_runner.py`
- `build/arm/local_arm_bench.py`

它们已经单独整理到这个分支：

- [`codex/arm-benchmark-tooling`](https://github.com/Cookie4Cat/cinderx/tree/codex/arm-benchmark-tooling)

对应文件链接：

- [`build/arm/remote_pyperf_runner.py`](https://github.com/Cookie4Cat/cinderx/blob/codex/arm-benchmark-tooling/build/arm/remote_pyperf_runner.py)
- [`build/arm/local_arm_bench.py`](https://github.com/Cookie4Cat/cinderx/blob/codex/arm-benchmark-tooling/build/arm/local_arm_bench.py)

### 这两个脚本分别负责什么

`remote_pyperf_runner.py` 主要负责：

- 在远端 ARM 机器上重建 candidate wheel
- 把 wheel 装进 `pyperformance` compat venv
- 运行真实 `pyperformance` worker
- 做 `same-loops`、warmup、bootstrap 注入这类正式 benchmark 配置

`local_arm_bench.py` 主要负责：

- 在本地组织 benchmark 参数
- 上传本地准备好的依赖或脚本
- 触发远端 benchmark
- 适合作为“开发机 -> ARM 验证机”的轻量入口

### 它们应该怎么管理

当前这两个脚本更像“bench tooling 分支上的开发辅助工具”，不是稳定 API。

更推荐的做法是：

- 代码单独放在 tooling 分支里，方便后续继续做 ARM A/B
- 文档里说明用途即可，不需要像核心优化逻辑那样详细维护
- 如果后续要清理主工作树，可以优先保留这一条 bench-tooling 分支，而不是把脚本混在优化分支里

需要注意的是：这两个脚本只在专门的 tooling 分支上维护，不保证在所有优化分支上都同步存在，所以文档链接统一指向 `codex/arm-benchmark-tooling`。

## 11. 一个简单的总原则

如果把这轮经验压缩成一句话，就是：

**先用真实 worker + focused profiling 找到最热的“可结构化热点形状”，再优先把 `CPython 3.14` 已经识别出来的 specialization 信息接进 CinderX；如果没有现成 specialization，就做一个保守、可回退、带 fallback 的窄 fast path。**
