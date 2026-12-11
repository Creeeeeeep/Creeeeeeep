# 🎒creep

做鸿蒙端侧应用和 Agent 运行时这两类东西：一边在 HarmonyOS 上把完整的小游戏写到真机可玩，一边在 Node.js 上搭多 Agent 会话的运行时骨架。

## 在做的东西

- **[harmony-game-center](https://github.com/Creeeeeeep/harmony-game-center)** — 鸿蒙 ArkTS / ArkUI（Stage 模型）单机双人同屏小游戏合集，一个大厅 + 6 款游戏，389 项逻辑用例全部通过，已在真机手测。
- **[agent-session-runtime](https://github.com/Creeeeeeep/agent-session-runtime)** — Node.js 写的多 Agent 会话运行时骨架：约 1.27 万行可读子集，105 项桥接单测，7 个自研 DSH 插件，`node mock/run.mjs` 可离线跑通全链路。 开发方式是 AI 辅助编码，我负责需求拆解、架构设计与验收。

## 记忆系统

给 QQ 里的陪伴型 Agent 做的一套本地记忆系统：跨窗口记住一个人。

[![记忆星图](https://raw.githubusercontent.com/Creeeeeeep/agent-memory/main/assets/star-map-v3.jpg)](https://github.com/Creeeeeeep/agent-memory)

- **分层记忆**：短期（`NOW.md`）/ 长期（`MEMORY.md`）/ 情景（日页与原话）分开落盘，各有写入纪律。
- **检索先量化再换方案**：50 题 A/B，整句关键词 hit@5 只有 4%，抽对查询词后 94% —— 该补 query rewrite，而不是换向量。
- **写入门控 + 上下文预算**：候选记忆先过证据门控再落盘；600K 预算、用到 80% 提示交接。

→ **[agent-memory](https://github.com/Creeeeeeep/agent-memory)** · 2534 条记忆、8 个星系的可视化在这里

## 技术栈

ArkTS / ArkUI / HarmonyOS · Node.js · Python · GitHub Actions

## 求职方向

2027 届，想找 AI Agent / 记忆系统 / 上下文工程 方向的工作：把模型、工具链和真实产品连起来，做出能跨窗口记住人的应用。
