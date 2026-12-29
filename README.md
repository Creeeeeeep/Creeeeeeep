# 🎒 creep · 2027 届

**求职方向 · AI Agent 开发 / 记忆系统 / 上下文工程**

我在做一个通过 QQ 交互的个人 Agent。换了聊天窗口，怎样让它记得上次聊到哪儿？两条消息同时到达，怎样让它按顺序处理，又不耽误其他人的会话？

这两个问题分别带出了一个 Python 记忆项目和一个 Node.js 运行时。

## [agent-memory](https://github.com/Creeeeeeep/agent-memory) · 为什么记过的事查不到？

问句里说的是“住处”，记录里写的是“房子”。为了弄清检索失败的原因，我在同一份历史快照上做了 50 题对照。

| 查询方式 | 前五条里有直接答案的问题数 |
| --- | ---: |
| 整句关键词 | 2 / 50 |
| 向量召回（严格口径） | 12 / 50 |
| 人工选择关键词 | 47 / 50 |

人工选词的 **94%** 让我决定优先研究查询构造。自动抽词的效果需要另行验证。公开仓库提供检索演示、分层存储和写入证据的设计记录，原始聊天留在本地。

[实验方法与局限](https://github.com/Creeeeeeep/agent-memory/blob/main/docs/retrieval-ab.md) · [Python 检索演示](https://github.com/Creeeeeeep/agent-memory/blob/main/scripts/retrieval_demo.py) · [索引设计](https://github.com/Creeeeeeep/agent-memory/blob/main/docs/indexes.md)

<details>
<summary>查看记忆星图 · 2,534 条活跃记忆，8 个星系</summary>

[![记忆星图，按来源分区，亮度表示衰减后的权重](https://raw.githubusercontent.com/Creeeeeeep/agent-memory/main/assets/star-map-v3.jpg)](https://github.com/Creeeeeeep/agent-memory)

图中展示的是 2026 年 12 月 10 日的脱敏快照。

</details>

## [agent-session-runtime](https://github.com/Creeeeeeep/agent-session-runtime) · 多会话如何排队和恢复？

我把本地系统的会话队列、消息去重、记忆注入和宿主调用整理成一套可以离线运行的 Node.js 示例。项目还包含 7 个 DSH 插件，并逐模块标注了原创、重写与上游代码的来源。

进入仓库根目录，使用 Node.js 20 或更高版本即可运行模拟宿主，无需接入真实聊天服务。

```bash
node mock/run.mjs
```

[队列实现](https://github.com/Creeeeeeep/agent-session-runtime/blob/main/bridge/src/queue.mjs) · [架构与取舍](https://github.com/Creeeeeeep/agent-session-runtime/blob/main/docs/architecture.md) · [模块来源](https://github.com/Creeeeeeep/agent-session-runtime/blob/main/bridge/README.md) · [CI 记录](https://github.com/Creeeeeeep/agent-session-runtime/actions)

## 其他作品

- [HarmonyOS 双人游戏中心](https://github.com/Creeeeeeep/harmony-game-center) · 用 ArkTS 和 ArkUI 开发六款同屏游戏。语音模仿评分用动态时间规整（DTW）对齐两段音高曲线。六套逻辑测试共 389 个断言，仓库中有真机截图。
- [Usagi Shima 自定义内容工具](https://github.com/Creeeeeeep/usagi-shima-custom-content) · 用 C# 在 Unity 游戏运行时注册自定义物品，配套素材生成工具和配置示例。

我使用 AI 辅助编码，负责需求拆解、架构设计、测试与验收。
