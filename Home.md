# nq.fleet Wiki

> AI 舰队治理插件 for opencode。10 个外星角色，60 个技能，22 本 playbook，一个调度器。

## 快速导航

| 页面 | 内容 |
|---|---|
| [What-Is-NQFleet](./What-Is-NQFleet) | 是什么 / 和普通 AI 编程差在哪（三系统 + 10 角色 + 诚实边界） |
| [Why-Governance](./Why-Governance) | 为什么需要权限 / 预算 / 判官（越权 · 烧钱 · 自审） |
| [The-10-Roles](./The-10-Roles) | 10 个角色：人设 / 激活 / 自治 / 预算 / 专责（真源 fleet.yaml） |
| [Playbook-Role-Mapping](./Playbook-Role-Mapping) | Fleet × Pstack 融合架构：三层架构 + 上游升级不破裂 |
| [Governance-Engine](./Governance-Engine) | 治理引擎实现到什么程度（权限 / 预算函数 + 运行时边界） |
| [Judge-And-Receipts](./Judge-And-Receipts) | 判官闸序列 + SHA 回执（作者 ≠ 判官 · fail-closed） |
| [Install-And-First-Dispatch](./Install-And-First-Dispatch) | 怎么装、怎么第一次点名派发（git clone + 点名派活） |
| [Dispatch-And-Delegation](./Dispatch-And-Delegation) | 委托表怎么注入、编排器怎么按语义派活 |
| [Permissions-And-Human-Only](./Permissions-And-Human-Only) | 权限位 + 人类专属动作 + 约束面只读 |
| [CMO-Program](./CMO-Program) | 推广 Program：9 篇系列 / 1天1篇 / 三端同源 / 数据追踪 |
| [Luban](./Luban) | 鲁班（fleet-luban）角色人设 v2 — Git/PR 自主闭环 |
| [Architecture](./Architecture) | 三系统融合架构深度解析 |
| [Four-Layer-Fusion](./Four-Layer-Fusion) | 四层融合架构设计：oh-my-opencode × 野心 × Fleet × Pstack |
| [Multi-Repo-Workspace](./Multi-Repo-Workspace) | 多仓工作区（nq.fleetcli）：一个 terminal 管多个仓库 + 交付守护进程 |
| [Fleet-Persona-Dispatch](./Fleet-Persona-Dispatch) | Fleet 人设设计 + 长任务派发（OntoLoom OS 实战） |
| [Ambition-Framework](./Ambition-Framework) | 有野心地使用 AI：Altitude/Depth/Range 决策框架 + 三级升阶阶梯 + per-role 指引 + 内联四问 + 判官设计边界 |
| [Community-Strategy](./Community-Strategy) | 社区影响力策略和 90 天执行计划 |
| [AI编队Dispatch错误案例](./AI编队Dispatch错误案例) | category vs subagent_type 派发案例与修复 |
| [Configuration-Principles](./Configuration-Principles) | 免费模型（pangu）vs 付费（go）两种配置档案原理 |
| [Case-Study-CMO-Long-Task](./Case-Study-CMO-Long-Task) | 案例：用 nq.fleet 派发 AI 编队跑 CMO 长任务（活案例 + 诚实边界） |
| [Moke-Persona-Design](./Moke-Persona-Design) | 墨客按文档类型切换什么写作人设？ |

## 项目链接

- **GitHub**: https://github.com/shuxiaoer/nq.fleet
- **Feature Tree (GitHub Project)**: https://github.com/orgs/shuxiaoer/projects/5
- **README (EN)**: [README.md](../blob/main/README.md)
- **README (中文)**: [README.zh.md](../blob/main/README.zh.md)
- **CONTRIBUTING**: [CONTRIBUTING.md](../blob/main/CONTRIBUTING.md)

## Fleet 角色速查

| Agent | 人设 | 专长 |
|---|---|---|
| `fleet-xiaomantou` | 小馒头 | 全栈交付 |
| `fleet-ningque` | 寕缺（CTO） | 技术架构 |
| `fleet-tingtingyuli` | 亭亭玉立 | 前端设计 |
| `fleet-zhuomuniao` | 啄木鸟 | 仓库治理 |
| `fleet-luban` | 鲁班 | 工程实现 + Git/PR 闭环 |
| `fleet-moke` | 墨客 | SDD/文档 |
| `fleet-huashi` | 画师 | React 开发 |
| `fleet-suanpan` | 算盘 | 需求闸 |
| `fleet-maotouying` | 猫头鹰 | 工程洞察（只读） |
| `fleet-panguan` | 判官 | 独立裁决（只读） |

## 三系统架构

```
┌─ oh-my-openagent（框架层）──────────────────────────┐
│  Sisyphus 调度器 + task 工具 + category 系统        │
└───────────────────────┬──────────────────────────────┘
                        │ Fleet delegation table 注入
                        ▼
┌─ nq.fleet Fleet（治理层）───────────────────────────┐
│  10 角色注册表 + L0-L3 权限 + 预算 + 判官 + 账本   │
└───────────────────────┬──────────────────────────────┘
                        │ skill 工具加载
                        ▼
┌─ pstack（能力层）──────────────────────────────────┐
│  60 skills + 22 playbooks + poteto-agent          │
└────────────────────────────────────────────────────┘
```

## 许可证

MIT。Copyright (c) 2026 Lauren Tan（pstack 上游）+ nq.fleet contributors。
