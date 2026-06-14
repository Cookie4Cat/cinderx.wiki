# 上游回合计划与规范（两周集中战役版）

> 范围：facebookincubator/cinderx `02f98d8e`(2026-04-24) → `97e934a7`(2026-06-10)，约 270 个 commit
> 基线：oe-cinderx/master `23bbb766`
> 周期：10 个工作日，人 + agent 结对，blue-server-105 基准机专用
> 目标：跟踪面对齐至上游 06-10 + 两周内新增量，干净 apply 率恢复 80%+

---

## 1. 总原则（四条，全程不破例）

1. **按上游时间序重放**：上游 commit 顺序即依赖顺序，不重排、不挑食。地基和性能 commit 在各自的自然位置落地。
2. **跟踪面按路径划定，不按主题**：`cinderx/Jit/**`、`cinderx/Common/**`、`cinderx/RuntimeTests/**`、构建文件（CMakeLists/setup.py）→ 默认合；Meta 内部基建（fbcode_builder/getdeps/BUCK/pyre）、未发布平台独立文件、Static Python（PythonLib/compiler 隔离部分）→ 默认跳。**动机是 Windows/FT 但碰了跟踪面文件的，照合**（预期中性）。
3. **commit 层 1:1，合并只在 MR 层**：每个上游 commit 独立 `cherry-pick -x`；受 CLA 门禁约束 author 为移植者本人，出处与归属按 §5.1 双 trailer 规范补足。MR 层分组为"地基 MR"（一段时间区间的全部地基，预期中性）和"假设 PR"（一个性能假设，单独归因）。**禁止 squash。**
4. **每个 MR 的性能变化可归因**：地基 MR 归因为"零"（基准在噪声带内即过门禁），假设 PR 与直接父提交 A/B。

### 1.1 冲突工具基线配置（D1 在同步工作仓库生效）

```bash
git config rerere.enabled true        # 记录每次冲突的解法，相同冲突自动复用
git config rerere.autoUpdate true     # 复用解法后自动暂存，减少手工步骤
git config merge.conflictStyle zdiff3 # 冲突标记三栏显示（ours/base/theirs）
```

- **rerere**：自有特性接触点（OSR 挂钩、FrameHeader::deopt_idx、TreeIter）产生的冲突会在每周重放中反复出现，rerere 记住一次解法后自动重放，是稳态期冲突成本趋零的关键。解法缓存在本地 `.git/rr-cache`，**重放统一在固定的同步工作仓库进行，不要换克隆**。
- **zdiff3**：三栏冲突标记里 base 摆在中间，"上游把 X 改成 Y、我们把 X 改成 Z"一目了然。解冲突先看 base 再判断双方意图，**禁止盲选一边**。
- **range-diff**：每个地基 MR 合入前跑 `git range-diff <上游区间> <本地重放区间>`，输出即"我们的版本 vs 上游原版"的逐 commit 适配差异，直接粘进 `Conflicts:` 段和 MR 描述。
- rerere 是机器记录，人类记录仍然必须有：人工解过的每个冲突在 commit message 的 `Conflicts:` 段留一行（文件 + 一句话原因），见 §5.1。

## 2. 第 0 步交付物：分类登记册（D1，agent 生成 + 人审定）

对全部 ~270 个 commit 生成 `sync_registry.csv`，字段：

```
sha | date | subject | 分类(合/跳/评估) | 批次 | MR归属 | 跳过原因 | 状态
```

**"评估"项 D1 必须由人拍板**（不许悬挂）：

| 项 | 决策点 |
|---|---|
| `5a086354` JIT 环境变量重命名 | 会破坏现有 PYTHONJIT* 脚本/CI——合则同步改基建，跳则记永久差异 |
| `3bcf33d6`/`95846d08`/`71016e2e` CPython 3.14.4/.5 导入 | 是否跟版本？跳过则后续 commit 可能假设 3.14.5，记冲突源 |
| `17d55edb` Instrumentation 默认开 | 对 JIT 行为有影响，需评估 |
| `691fc723` 等 Windows 系动共享文件的 | 逐个看 diff，碰跟踪面就合 |
| `ca0b6281` fmt 12.1 升级 | 依赖升级，构建侧确认 |
| `28a57df8` revert 对 | revert 与被 revert 项成对处理（都合或都跳） |
| `a3edd680` 系 deferred-RC（FT） | 碰共享帧代码 → 建议合（GIL 构建下预期中性），保未来合并面 |
| `580426e2` 系 GC 代码生命周期 | 裁剪线候选，默认缓 |

## 3. 批次划分（按上游时间段）

### B0 正确性 fast-track（不等顺序，最先走）
`c975d7b5`(ARM 内存泄漏)、`939029f1`(LIR Sub 误编译)、`8913037d`(spill 保活)、`f4fe548b`(3.14 subscript specialization)、`5571e9ce`(虚拟迭代器 send)、`ef13f1b9`(deopt 填值锁)、`118f2688`(测试泄漏) + 全程剩余 ~8 个修复的逐项排查。
**每项必须先回答：oe 树上该 bug 是否存在/是否已被自研修复（如 !86）覆盖。**

### B1 上游 04-24 ~ 05-06
- 地基 MR #1：`f9cb2992`(deopt→LIR)、`0c199e60`/`0b627647`/`5475cc4b`、`9be10c8d`、`358962aa`、`d69f3087`、`ec317cdc`(删 kYieldInital)、`1f2e103c`(prologue 顺序)、`6b8742c8`(分支松弛)、清理系
- 假设 PR：`73ec3cb5`+`2c5d704a`(hidden visibility)、`f0ca0179`(TLS vectorcall)、`d212ecbe`(compact guards)、`5e91a09b`+`1d8a9974`(immortal 包)、`96d28661`(leaf periodic)、`870e4697`(UpdatePrevInstr)、`e9b3e4b8`(kwarg，裁剪线候选)

### B2 上游 05-07 ~ 05-14（帧地基重头）
- 地基 MR #2：`828037ef`/`d3ec372e`(RegisterSet)、`15afb000`(IndirectJump/Branch 合并)、`05f66202`(PhyLocation)、`2c935315`(栈分配帧)、**`d765ac42`(去 RTFS)** ← 全战役最高风险点，OSR/deopt_idx/TreeIter 适配在此
- 假设 PR：`92462dd6`(StorePair+list/tuple)、`4ebb1d21`(帧初始化 stp)、`5cf99e82`(TLS fallback，并入基建)、`427b1ba2`(Linux LTO 评估)
- 顺路工具：`98994364`/`d6a818ce`(基准基建)

### B3 上游 05-15 ~ 05-26
- 地基 MR #3：`acd752f6`(inliner OSS 启用)、`9c889b2c`(帧入口统一表)、清理系（`aaa4a8a9`/`94102f78`/`2ad8fc28`/`d7b416f9`/`f4216267`）、`93927c45`
- 假设 PR：`ff7a9321`(cbz/cbnz)、`d528366e`(位分支)、`e76ac5c5`(regalloc last-use，挂 regalloc 强门禁)、**`51727d5f`(unlink 内联)**
- 工具：`195f656f`(GDB)

### B4 上游 05-27 ~ 05-29
- 地基 MR #4：**`5f0f1bf5`+`85759c92`+`ab96a962`(Operand 扁平化三连)**、`8fea7470`(配套 HIR 期望)
- 假设 PR：`08bbd9c1`+`00fbcbf5`+`a2b01bf5`(subscript 三连，先对比自研 !43/!51)、`c5ff9aa1`(unlink 合并)

### B5 上游 06-01 ~ 06-10
- 地基 MR #5：`8e2529b2`(死代码)、`b3e36afb`、`be1327dd`、`c15dacc0`、`4b5f23d8`(LIR 指令定义拆分)、**`c879b2dd`(指令选择框架)**、`43b1c7a5`、`4a81d8c2`(borrows 再生成)
- 假设 PR：**`aeabc7d3`(帧 refcount 消除)**、`0ff2b02c`(内联释放)、`d7c45384`(IC 不全重置)、`fecc592c`+`e3f93f10`(__getattr__ cache，裁剪线候选)、`21d97b23`(日志 outline)、`cf8f2567`(JIT_THROW cold)、`805bbe9a`(code 不朽化)、**`dc2ea12e`(comparecc)**、`97e934a7`(trampoline frames)
- 基建：`d687ef79`(RuntimeTests OSS)、`edca066c`(HIR→iongraph)、`cb153059`(guard 日志)

### B6 战役期间新增量
每日 sweep 追加到队尾，D9–D10 处理。

## 4. 两周日程（三泳道）

| 日 | 人 | Agent | 基准机 |
|---|---|---|---|
| D1 | 审定登记册"评估"项；定噪声带方法 | 生成登记册；服务器 full clone；冲突工具配置（§1.1）；搭台账 | **基线 ×3 轮**（确立噪声带，全部归因的锚点）|
| D2 | 审 B0 修复（重点：与 !86 根因对比）| B0 全部 port + 各项回归测试 | B0 验证（预期中性）|
| D3 | 审地基 MR #1 | 重放 B1 地基；起草 B1 假设 PR | 地基 MR #1 L1 门禁 |
| D4 | 审 B1 假设 PR | B2 地基重放；**RTFS 适配方案文档**（先文档后代码）| B1 假设 PR A/B 流水（夜间排队）|
| D5 | **审 RTFS 适配方案 + 地基 MR #2**（本周最重审查日）| RTFS/帧地基实现 | 续 B1 A/B；地基 MR #2 L1 |
| D6 | 审 StorePair/帧初始化 PR | B3 地基 + 假设 PR 起草 | **B2 L3 强门禁**（见 §6）|
| D7 | 审 B3（重点 unlink 内联）| B4：Operand 三连重放 + subscript 对比报告 | B3 A/B 流水 |
| D8 | 审 Operand 地基 + B4 假设 PR | B5 地基 + 假设 PR 起草 | B4 门禁（Operand 地基中性验证）|
| D9 | 审 B5 | B6 新增量处理；台账核对 | B5 A/B 流水 |
| D10 | 终审；裁剪决策 | 总 A/B 报告；wiki 文档；上游回馈 PR 草稿 | **终态 vs D1 基线全量对照** + 台账闭环校验 |

流水线规则：agent 永远比基准机领先一个批次；人审永远在基准结果出来前完成（结果只决定放行/打回，不阻塞下一批开工）。

## 5. 开源合规规范

### 5.1 commit 级规则

> 仓库约束：CLA 门禁要求 author 必须为已签署贡献协议者，因此**不保留上游 author，所有移植 commit 的 author 统一为移植者本人**。此决定及依据记录于本文档，供审计引用。归属通过以下 trailer 补足，三者缺一不可。

1. 标准移植流程：
   ```bash
   git cherry-pick -x <sha>                     # 保留原 message + 自动尾注 (cherry picked from commit <sha>)
   git commit --amend --reset-author --no-edit  # author 改为本人
   # 脚本追加：Co-authored-by: <原作者名> <原作者邮箱>
   #           Signed-off-by: <本人>
   ```
   本人 `Signed-off-by` 依据 DCO 条款 (b) 签署（基于既有开源许可的工作、有权提交），含义是"我有权提交"而非"我原创"。
   - 待确认项：CLA 门禁是否也扫描 `Co-authored-by` trailer；若拒绝未签署者出现在 trailer，降级用 `Originally-by:` 或正文归属段（sha 证据不受影响）。
2. 原始英文 message 一字不改；冲突适配追加 `Conflicts:` 段（文件 + 一句话原因）
3. 上游新文件保留 `Copyright (c) Meta Platforms, Inc. and affiliates.` 头
4. 适配量大（diff 与上游差异 >30%）改用 backport 头格式：

```
<type>(<scope>): <subject>

mainline inclusion
from facebookincubator/cinderx main
commit <sha>[, <sha>...]
category: performance | bugfix | cleanup
Reference: https://github.com/facebookincubator/cinderx/commit/<sha>

<原始 message 或终态移植说明>

Adapted for this tree:
- <与上游版本的差异，逐条>

Signed-off-by: <you>
```

5. 无论标准流程还是 backport 头格式，**sha 引用（`cherry picked from` 或 `mainline inclusion`）+ `Co-authored-by` 双 trailer 是底线**：sha 是出处的硬证据，`Co-authored-by` 是机器可解析的作者归属；散文式提及不能替代 trailer。

### 5.2 MR 级规则
1. MR 标题沿用 `!NN 【类别】` 惯例；MR 描述含：provenance（上游 sha 列表）、适配说明、门禁结果表、台账行
2. **平台侧禁用 squash 合并**——保留 cherry-pick 序列
3. 跳过项登记进 `sync_registry.csv`（含原因），随机制文档进仓库——"评估过决定不合"必须可审计

### 5.3 社区姿态
- D10 提交至少一个上游回馈 PR（首发：descriptor IC watcher 生命周期修复，`019ce64b` 中上游缺失的部分）
- README 增补 fork 声明：基于 facebookincubator/cinderx（MIT）、同步策略、差异概述

## 6. 测试门禁粒度

### 门禁等级定义

| 级 | 内容 | 耗时 | 适用 |
|---|---|---|---|
| **L0** | Debug+Release 构建、RuntimeTests 全量、test_cinderjit 冒烟 | ~30min | 地基 MR 内每个 commit（agent 自动跑） |
| **L1** | L0 + 受影响域专项套件（kunpeng 系）+ HIR 期望文件再生成并 review + debug 构建 totalrefcount 平衡（代表性负载） | ~1.5h | 每个 MR |
| **L2** | L1 + pyperf A/B vs 直接父提交 ×3 轮：帧/调用类→19-bench sweep；噪声级微优化→定向微基准 + sweep 仅验无回归；附 deopt 计数对比 | 半天 | 每个假设 PR |
| **L3** | L2 + 全量 pyperformance 一轮 + 强化项：OSR 全套（osr_*_test）、生成器/协程套件、sys._getframe/introspection、EAFP deopt 计数、regrtest -R 3:3 选定模块（refleak） | 1 天 | 高危批次 |

### 适用矩阵

| MR 类型 | 门禁 | 中性判定 |
|---|---|---|
| 地基 MR | L1 + sweep 一轮 | geomean 落在 D1 噪声带内 → 过；出带 → 必须解释或打回 |
| 假设 PR | L2 | 报告 Δgeomean + 逐基准，写入台账 |
| **B2 帧地基（去 RTFS）** | **L3** | 任何基准 ±2% 外都要逐一归因 |
| **帧链性能（51727d5f/aeabc7d3 等）** | **L3** | 同上 + 与假设的预期方向核对 |
| B0 正确性 | L1 + 该 bug 的针对性回归测试（必须先红后绿） | 预期中性 |
| regalloc 触碰（e76ac5c5/939029f1/8913037d） | L2 + 全套件 Debug 跑（regalloc 错误是静默错值，普通门禁抓不住） | — |

### 噪声带（D1 建立，全程引用）
基线连跑 3 轮 19-bench sweep，每基准取 max-min 离散度，噪声带 = max(离散度, 0.5%)。所有"中性"判定、所有归因报告引用同一张噪声带表。

## 7. 归因台账（D1 建表，D10 闭环）

```
MR | 上游sha | 假设 | 预期Δ | 实测Δ(geomean) | 关键基准 | 门禁级 | 放行人
```

D10 闭环校验：**Σ(各 PR 实测Δ) ≈ 终态 vs D1 基线总Δ**（容差 = 噪声带）。对不上 = 有未归因变化，必须找到来源才算战役结束。这张表直接进 wiki 性能归因记录。

## 8. 裁剪线与回滚

**进度落后时按序裁剪**（移入稳态周处理，不影响地基重放序列完整性）：
1. `580426e2` 系 GC 代码生命周期（默认就缓）
2. `fecc592c`+`e3f93f10` __getattr__ cache + `d7c45384`
3. `e9b3e4b8` kwarg
4. `21d97b23`/`805bbe9a`/`cf8f2567` 微优化组

**永不裁剪**：B0 正确性、全部地基 MR、帧链。裁性能不裁地基——地基是本金，性能是利息。

**回滚规则**：MR 是回滚单元。地基 MR 回滚 = revert 整个 MR（后续地基依赖它，回滚即暂停重放序列，修复后重进）；假设 PR 回滚不影响地基序列。**验证带宽不足时宁可延期，不跳门禁。**

## 9. 角色分工

| | Agent | 人 |
|---|---|---|
| 登记册/分类 | 生成 + 初判 | 拍板"评估"项 |
| 重放/冲突 | cherry-pick、冲突初解、适配草稿 | RTFS 适配方案审定、所有 MR review |
| 测试 | L0 自动跑、测试代码起草、HIR 期望再生成 | L1+ 放行 |
| 基准 | 脚本、排队、报告、台账维护 | 出带异常的归因判断 |
| 文档 | provenance、MR 描述、wiki 草稿 | 终审 |

人的日投入预算：review 300–800 行 + 1–2 个放行决策 ≈ 3–4 小时/天。超出即触发裁剪线。

## 10. 完成定义（DoD）

- [ ] 登记册 270 项全部状态为 已合/已跳(有原因)/已裁剪(进稳态队列)
- [ ] oe master 跟踪面对齐至上游 06-10 + 战役期增量
- [ ] 归因台账闭环（Σ各PR ≈ 总Δ）
- [ ] 干净 apply 率抽测 ≥ 80%（取上游最近 20 个跟踪面 commit 试 apply）
- [ ] 至少 1 个上游回馈 PR 已提交
- [ ] wiki 三件套：sync 政策、噪声带与台账、本次战役复盘
- [ ] 稳态机制启动：下周一第一次例行 sweep 排上日历
