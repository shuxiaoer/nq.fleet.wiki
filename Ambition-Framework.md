# Ambition Framework

> 把"有野心地使用 AI"落地到 Fleet 角色：三种野心（Altitude / Depth / Range）的决策框架、注入机制、per-role 指引、以及 Depth 四问 playbook。方法来源：Felix Rieseberg（Anthropic 工程主管，Claude Code 桌面版负责人）*"How to be more ambitious: A tutorial for humans with models"*。

## 一句话原理

模型能力在某些方向惊人、在另一些方向不足（Terence Tao 语）。"有野心"不是更努力，而是把任务往上、往深、往宽三个方向推。Fleet 把这三种野心编码进每个角色的 system prompt，让角色默认按野心工作，而不是只完成被要求的任务。

## 四种野心（Speed 略）

| 野心 | 回答的问题 | 触发条件 | 动作 |
|---|---|---|---|
| **Speed** | （同样活干得更快） | 已成熟，略过 | — |
| **Altitude（高度）** | **目标本身对不对？** | 任务是症状（一个 bug、一个一次性请求），照做之后人类还得重复同一类工作 | 找目标之上的目标：让这一类不再发生，或留下 durable workflow 把人类从循环里去掉 |
| **Depth（深度）** | **方法对不对？** | 正要用默认/朴素工具执行（猜、printf、markdown 表格、给自己打分） | 换专家工具；设不合理但可解的目标；对抗性挑战假设；产出新知识；交外部判官 |
| **Range（广度）** | **组队对不对？** | 任务需要你不拥有的领域，或验证会变成自评 | 名词换动词；用 `task(subagent_type="fleet-<roleId>")` 组队；不角色扮演 |

**决策顺序：Altitude → Depth → Range。** 目标错了，方法和组队都无意义。每种野心给一个二元触发测试，角色无需重新推导即可判断何时用哪一种。

## 注入机制（技术细节）

野心内容通过三个位置进入角色 prompt，全部在 `fleet/agents.js` 运行时构建（fleet/ 不在 build 的生成集内，改它不影响确定性门禁）：

| 位置 | 内容 | 渲染函数 |
|---|---|---|
| `AMBITION_FRAMEWORK` const | 共享框架：三种野心的定义 + 决策测试 + 判官/派发接线 | `buildFleetRolePrompt` 注入到每个角色 prompt |
| `ROLE_SKILLS[roleId].ambition` | per-role 一条 Altitude + 一条 Depth（按职能定制） | `buildRoleSkillSection` 渲染为 `### 本角色野心指引` |
| `fleet/playbooks/depth.md` | Depth 四问改写程序（可复用 playbook） | 角色按需 `Read`（路径相对 package root） |

注入顺序（`buildFleetRolePrompt`）：身份 → 人设 → 决策权 → worker 规则 → pstack 能力指引（含 `AMBITION_FRAMEWORK`）→ 角色 skill + 野心指引 → 其他 skill → 协作指南 → 约束。

### 判官与派发接线

- **外部判官**：Depth 的"用外部判官"接 `fleet-panguan`（判官，L0 read-only，作者≠判官，SHA 绑定，回执验证）—— Fleet 已有的独立裁决角色，正好是"永远不要让模型给自己打分"的落地。
- **组队**：Range 的"assemble the crew"接 `task(subagent_type="fleet-<roleId>", ...)` —— Fleet 已有的派发机制（不是 category=，那会落到 Sisyphus-Junior）。

## Per-role 野心指引（全部 10 个角色）

| 角色 | Altitude（目标之上的目标） | Depth（领域专家的硬工具） |
|---|---|---|
| `fleet-xiaomantou` 小馒头 | 不只交付功能——端到端闭环（从需求到合并后送达）；不只做完——留下可复用的路径 | 用全栈硬工具（前后端契约、测试、部署检查），不是拼凑 |
| `fleet-ningque` 寕缺 | 不只选技术——做让未来变更变便宜的解耦决策；不只画边界——设计能自验证的架构 | 用架构硬工具（blast-radius、依赖图、迁移成本模型），不是感觉 |
| `fleet-tingtingyuli` 亭亭玉立 | 不只样式——设计交互模型；不只好看——设计可访问性和信息层级 | 用设计硬方法（HIG、token 系统、可用性检查），不是感觉 |
| `fleet-zhuomuniao` 啄木鸟 | 不只清理——防复发；不只治理——让仓库自维持 | 用治理硬工具（历史搜索、漂移检测、声明式 lint），不是手工 |
| `fleet-luban` 鲁班 | 不只修这个 bug——让这一类 bug 不可能再发生（加测试、加 lint 规则、加类型）；不只交付功能——留下 durable workflow | 用真正的工具（调试器、profiler、类型系统、property test），不是 printf 调试；选不合理目标并坚持可解 |
| `fleet-moke` 墨客 | 不只写 spec——设计能自验证的变更（每个 requirement 有可执行 scenario） | 用规格驱动硬方法（delta spec、可执行 scenario），不是散文 |
| `fleet-huashi` 画师 | 不只建页面——设计组件系统；不只实现 UI——留下可复用的设计令牌 | 用前端工程硬工具（组件树、状态模型、性能预算），不是堆代码 |
| `fleet-suanpan` 算盘 | 不只查积压——决定什么不该建；不只准入——做需求侧闸门 | 用需求评估硬方法（价值/成本矩阵、背压门），不是拍脑袋 |
| `fleet-maotouying` 猫头鹰 | 不只找这个 bug——找这一类 bug；不只审计——设计防复发的门禁 | 用审查硬工具（blast-radius、vulture、lint 规则），不是读代码 |
| `fleet-panguan` 判官 | 不只验证这个主张——验证产出本身；不只判 PASS——保证证据可复现 | 用判官硬方法（SHA 绑定、回执、输入摘要、作者≠判官），不是自评 |

## Depth 四问 playbook（`fleet/playbooks/depth.md`）

用户的"四问改写"提示词做成可复用 playbook，按需 Read。四问：

1. **What would a top pro do that I'm not asking for?** —— 这个领域的第一名会做什么，是任务描述里没要求的？（Q1 是 persona 里原本缺的一条）
2. **Rawest material.** —— 我拿到的是加工过的材料，还是最原始的？回到原始数据/日志/复现，不从二手摘要推断。
3. **Specific methods + tools.** —— 点名工具（数据库、统计模型、profiler、property test、blast-radius），不是"我会认真做"。
4. **What besides me would prove it right?** —— 外部判官（`fleet-panguan`）、可复现证据、SHA 绑定回执。永远不要让模型给自己打分。

回答完四问，重写交付物：把"我会做 X"改写成"我用工具 T 在原始材料 M 上，产出可复现的证据 E，交外部判官 J 验证"。

## Persona vs 任务提示词边界（4-gate 测试）

什么注入 persona（永久），什么留在任务提示词（单次）？内容注入 persona 必须**同时**满足四条：

| Gate | 含义 |
|---|---|
| **Standing** | 对角色的每一次执行都成立，不是只对一个任务 |
| **Role-derived** | 来自角色职能（scorecard_dim / 域），不是来自具体交付物 |
| **Non-redundant** | 不被其他 persona 块已覆盖 |
| **Token-justified** | 每次派发的 token 成本值得这个行为改变（persona 每次派发都注入） |

应用到四问：

| 内容 | Standing | Role-derived | Non-redundant | Token-justified | 结论 |
|---|---|---|---|---|---|
| 三型框架 + 决策测试 | ✓ | ✓ | ✓ | ✓ | **注入**（已在 `AMBITION_FRAMEWORK`） |
| 判官/派发接线 | ✓ | ✓ | ✓ | ✓ | **注入**（已存在） |
| per-role Altitude + Depth | ✓ | ✓ | ✓ | ✓ | **注入**（已存在，10 个角色都点名了硬工具） |
| 四问**程序** | ✓ | ✓ | **✗**（与现有 Depth 散文重叠：Q3↔专家工具、Q2↔对抗假设、Q4↔外部判官） | **✗**（每次派发都膨胀，边际行为改变小） | **Playbook，非 persona** |
| 四问**实例**（showcase PRD） | **✗**（一次交付、一个域） | **✗**（任务派生） | — | — | **只做任务提示词，永不注入** |

**结论**：注入方法（四问程序做成 playbook），不注入实例（showcase PRD 留在单次任务提示词）。Q1 是 persona 里真正缺的，所以 playbook 不是纯冗余——它把重叠的动作重构为自问 + 显式改写步骤。

## 编队调度表接线（`src/index.js`）

`fleetBlock()`（每轮注入的 `<fleet-delegation-table>`）加了一行野心原则，让调度器也按野心路由：

```
野心框架（Felix Rieseberg）：Fleet 角色按 Altitude（目标之上的目标）/ Depth（像领域专家那样用硬工具）/ Range（调多个领域组队）工作，不只完成任务。
```

## 验证

| 项 | 结果 |
|---|---|
| `npm run check` | 60 skills, 22 playbooks, 2 agents, 11 guide, 97 commands, deterministic rebuild, zero cursor-isms |
| `npm test` | **114 pass / 0 fail**（含 `fleet role prompt carries the ambition framework and per-role ambition`） |
| `npm run verify` | check + tests + smoke（source + tarball）全绿 |
| 真机渲染 | fleet-luban / ningque / panguan / huashi 的 prompt 均含 `## 野心框架`、`### Altitude/Depth/Range`、`fleet-panguan`、`fleet/playbooks/depth.md` 指针、`### 本角色野心指引` |

## 文件

| 文件 | 改动 |
|---|---|
| `fleet/agents.js` | `AMBITION_FRAMEWORK` const（决策框架 + Depth→playbook 指针）；`ROLE_SKILLS` 10 个角色的 `ambition` 字段；`buildRoleSkillSection` 渲染 `### 本角色野心指引`；`buildFleetRolePrompt` 注入框架 |
| `fleet/playbooks/depth.md` | 新增：Depth 四问改写程序（按需 Read） |
| `src/index.js` | `fleetBlock()` 加一行野心原则 |
| `test/plugin.test.mjs` | 新增 ambition 渲染断言 |

## 相关

- [Fleet-Persona-Dispatch](./Fleet-Persona-Dispatch) — Fleet 人设设计 + 长任务派发实战
- [AI编队Dispatch错误案例](./AI编队Dispatch错误案例) — category vs subagent_type 派发（Range 组队机制的基础）
- [Governance-Hardening](./Governance-Hardening) — 决策权 / 判官 / 账本等治理加固
- 方法来源：Felix Rieseberg, *"How to be more ambitious: A tutorial for humans with models"*（Anthropic 工程主管）
