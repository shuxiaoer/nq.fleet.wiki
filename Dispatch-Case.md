# Dispatch Case: category vs subagent_type

> 一个真实案例：为什么用 `category=` 派发 fleet 角色会失败，以及怎么修。

## 症状

派发 `task(category="visual-engineering", ...)` 期望落到 fleet-huashi（前端角色），实际落到 **Sisyphus-Junior**（通用执行器）。表现为：子代理没有加载 fleet 角色的 persona、权限边界、协作指南，产出质量与角色预期不符。

## 诊断

`task` 工具有两条派发路径，**只有一个注册表**：

| 参数 | 路径 | 命中谁 |
|---|---|---|
| `category="visual-engineering"` 等 | Sisyphus-Junior category 优化模型 | Sisyphus-Junior（通用执行器） |
| `subagent_type="fleet-huashi"` 等 | 直接 agent | fleet-huashi / fleet-luban / ...（nq.fleet 注册） |

fleet 角色由 nq.fleet 插件注册（`fleet/agents.js` 的 `buildFleetAgents` → `src/index.js` 的 config hook 写入 `cfg.agent`）。它们**只在直接 agent 路径可达**；`category` 路径从不查询 fleet 注册表。

验证：
- `task(subagent_type="fleet-huashi")` → `Agent: fleet-huashi`
- `task(category="visual-engineering")` → `Agent: Sisyphus-Junior`

## 根因

两条派发路径，一个注册表。`category` 是 Sisyphus-Junior 的 category 优化模型 lane；`subagent_type` 是直接 agent lane。fleet 角色只在后者。用 `category=` 派发 fleet 工作会静默回退到 Sisyphus-Junior。

## 修复（三层）

1. **运行时守卫**（`src/index.js` `tool.execute.before`）：task 以 `category=` 派发且无 `subagent_type` 时，向 prompt 注入纠正提示，告知派发者改用 `subagent_type="fleet-<roleId>"`。
2. **Lint 门禁**（`scripts/check.mjs` `fleet-dispatch` 组）：校验守卫存在 + fleet agents 仍在 `potetoAgentNames`（issue #1 回归守卫）。
3. **仓门禁**（ontonexus `LR-FLEET-DISPATCH`）：扫描仓内源码禁止 `category="<Sisyphus-Junior category>"`。

## 规则

- **Fleet 角色派发一律 `subagent_type="fleet-<roleId>"`**：fleet-huashi / fleet-luban / fleet-suanpan / fleet-panguan / fleet-ningque / fleet-moke / fleet-zhuomuniao / fleet-maotouying / fleet-tingtingyuli / fleet-xiaomantou。
- **`category=` 只用于**：确实需要 Sisyphus-Junior 通用执行器的场景（机械式任务，不需要角色人设）。
- **不要同时给 `category` 和 `subagent_type`**：task 工具会拒绝。

## 相关

- Issue #10: category-based dispatch fix
- [Configuration-Principles](./Configuration-Principles) — 两种配置档案原理
