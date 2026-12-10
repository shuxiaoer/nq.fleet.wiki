# 案例：用 nq.fleet 派发 AI 编队跑一个 CMO 长任务

> 本页是「案例系列」的一篇，也是 nq.fleet 的活案例：我们用 nq.fleet 派发了一个 AI 编队，来完成「nq.fleet 自身内容推广策略」的长任务。它同时展示了 nq.fleet 的价值和它的诚实边界。

---

## 一、这个长任务要干什么

**任务**：CMO 启动一个长任务，派发对应的 AI 编队，深度分析 nq.fleet 在微信公众号「寜缺01」/ 知乎 / GitHub 仓库 wiki 上如何同步发布文章；内容要由浅入深（tutorial 系列 / 架构系列 / 原理系列 / 案例系列等）；终极目标是把 nq.fleet 在国内 star 做到 200K 以上。

**为什么这是一个典型的 nq.fleet 用例**：它是一个**模糊的长任务**——不是一句「写篇文章」能说清的。它需要拆成「产品理解 → 平台机制研究 → 优先级决策 → 技术骨干 → 诚实审计 → 文档产出」等多个子任务，每个子任务需要不同的专长。这正是 nq.fleet 要解决的「按语义意图派发编队」场景。

---

## 二、如何用 nq.fleet 派发 AI 编队

### 2.1 派发机制

nq.fleet 的意图路由由编排器层（Sisyphus，oh-my-openagent）实现：每轮对话，插件通过 `experimental.chat.system.transform` 钩子把 `<fleet-delegation-table>` 注入系统提示（src/index.js:168-173）；Sisyphus 读自然语言 domain/trigger，按语义把请求的每一部分匹配到对应角色，再 `task(subagent_type="fleet-<roleId>")` 派发（fleet/metadata.js:7-123）。

### 2.2 本次实际派发的编队

| Fleet 角色 | 专长 | 在本任务中负责 |
|---|---|---|
| `fleet-suanpan`（算盘） | 需求闸：积压检查、准入、优先级 | 内容系列优先级 + 准入闸 + 止损线 + 200K 判定 |
| `fleet-ningque`（寕缺，CTO） | 架构、技术选型、解耦、三系统融合 | 技术骨干：三系统融合、真能力 vs 诚实边界、架构/原理剧集大纲 |
| `fleet-maotouying`（猫头鹰） | 工程洞察：代码审查、架构审视、风险发现 | 诚实审计/风险登记（R1-R14 + A1-A15）+ 红线清单 |
| `fleet-moke`（墨客） | SDD：OpenSpec、PRD、技术文档 | 最终策略文档 + 案例 wiki（本页） |

**研究阶段**用的是内置 `explore`（代码库检索）和 `librarian`（外部文档/网络检索）——因为 nq.fleet 的 Fleet 角色覆盖代码/架构/UI/文档/需求/验证，**没有对应「外部研究」的角色**，所以这部分留在内置 agent。这是 nq.fleet 的诚实边界之一：编队不是万能的，研究类任务仍由内置 agent 补位。

### 2.3 编队协作

nq.fleet 的协作模型（fleet/agents.js 的 COLLAB_GUIDE）让角色之间可以交接：洞察（maotouying）交给工程（ningque），架构（ningque）交给文档（moke），任何角色都可以交给判官（panguan）。本任务里：
- `fleet-suanpan` 先定「哪些内容现在做、哪些暂缓、哪些不做」；
- `fleet-ningque` 产技术骨干，作为所有内容的事实基线；
- `fleet-maotouying` 做独立风险审计（作者≠审计）；
- `fleet-moke` 综合前面所有产出，写最终文档。

这正是 nq.fleet 推广的「按语义意图派发编队」的活演示。

---

## 三、产出了什么有价值的东西

1. **4 份研究**：产品资产清单、知乎平台机制、公众号平台机制、GitHub star 增长案例。
2. **3 份 Fleet 产出**：
   - 优先级表（现在做/暂缓/不做）+ 准入闸 + 止损线 + 200K 判定；
   - 技术骨干（三系统融合、真能力 vs 诚实边界、架构 A1-A4 + 原理 P1-P4 剧集大纲）；
   - 风险登记（R1-R14 + A1-A15）+ 红线清单。
3. **1 份策略文档**：`fleet/docs/content-strategy-master.md` v2（平台机制 + 由浅入深系列 + 同源 SOP + 200K 路线图 + 诚实审计）。
4. **1 份案例 wiki**：本页。

**最关键的诚实结论**：内容单独无法把 0 拉到 200K。200K 需要四个非内容杠杆同时成立——(a) 真发布并可用（npm 上线、CI 转绿、一条命令装、一个能跑的 demo），(b) 网络化采纳（oh-my-openagent 合作 + 插件目录 + 多 KOL 放大），(c) 成为其他工具的依赖，(d) 3-5 年复利。因此把 200K 重标为 36-60 个月北极星，5k@12mo 作为第一个里程碑。

---

## 四、诚实记录：这个任务也暴露了 nq.fleet 自己的边界

跑这个任务的过程中，nq.fleet 的真实边界被一一暴露——这本身就是最好的案例素材：

- **判官是关键词级**：本任务的风险审计里，我们实测判官引擎用 `/ok/` 子串匹配，"broken" 因含 "ok" 会假 PASS；中文 criterion 因零 token 会恒 FAIL（fleet/engine.js:64-72,74-86）。所以「智能判官」不能写。
- **意图路由依赖 oh-my-openagent**：本任务能自动派发编队，是因为装了 oh-my-openagent 的 Sisyphus；不装则没有自动派发（README.md:59）。
- **npm 未发布**：本任务的所有内容都只能走 git 安装路径（npm registry 404）。
- **预算/权限引擎无运行时调用者**：本任务里 suanpan/ningque/maotouying 的预算与权限边界，运行时只以 prompt 文本到达角色，只有判官的 edit:deny 是 opencode 强制的（architecture.md §7:572-576）。

**这就是 nq.fleet 的诚实姿态**：我们用 nq.fleet 跑这个任务，也如实记录它的边界。推广时讲清楚「意图路由是真的（需搭配 oh-my-openagent）」「治理引擎是真的（但运行时边界要诚实讲）」「判官是关键词级（语义判官委托 plugin 层）」，比吹嘘「智能 AI 编队」更能赢得懂行开发者的信任。

---

## 五、为什么这是一个好的案例

1. **它演示了 nq.fleet 的核心价值**：一个模糊的长任务，被拆成多个子任务，按语义意图派发给不同专长的 Fleet 角色——这正是「vibe coding 意图理解」的实现。
2. **它自带诚实边界**：案例里如实记录了判官关键词级、依赖 oh-my-openagent、npm 未发布、预算/权限无 runtime caller——这些边界反而让案例更可信。
3. **它可复现**：任何装了 nq.fleet + oh-my-openagent 的用户，都可以用同样的派发方式跑自己的长任务。
4. **它可推广**：案例本身产出的内容（策略文档 + 案例 wiki）就是 nq.fleet 的内容资产，反哺推广体系。

---

## 六、附：本案例的派发记录（可复现）

```text
# 研究阶段（内置 agent，无对应 Fleet 角色）
explore  ：nq.fleet 产品/资产清单
librarian：知乎平台机制
librarian：公众号平台机制
librarian：GitHub star 增长案例

# 编队阶段（Fleet 角色，按语义意图派发）
task(subagent_type="fleet-suanpan",  ...)  # 需求闸/优先级
task(subagent_type="fleet-ningque",  ...)  # CTO 技术骨干
task(subagent_type="fleet-maotouying", ...)  # 风险审计
task(subagent_type="fleet-moke",    ...)  # 文档产出
```

> 诚实注：本任务运行中，Fleet 角色会话多次 stall/aborted（suanpan、maotouying、moke），部分产出由编排者直接收尾。这本身也是 nq.fleet 当前成熟度的真实记录——编队能跑，但稳定性仍在早期。
