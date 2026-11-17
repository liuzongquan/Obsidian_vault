---
title: "SWE-WhatIf: Simulating Real Users of Coding Agents from Recorded Session"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21095"
tags: ["SWE-WhatIf", "用户模拟", "编码Agent"]
---

# SWE-WhatIf: Simulating Real Users of Coding Agents from Recorded Session

论文提出SWE-WhatIf用记录会话建模用户意图回放编码Agent，89个真实会话中回复最接近真实用户。

[阅读原文](https://arxiv.org/abs/2611.21095)

## 内容

arXiv:2611.21095v1 Announce Type: new
Abstract: Recorded sessions between users and coding agents offer a way to evaluate how agents complete real-world tasks and interact with users. However, these sessions cannot simply be replayed with new agents, because recorded user replies may no longer apply when an agent takes a different trajectory. We introduce SWE-WhatIf, which replays recorded sessions with new agents by modeling the user's intents, the criteria for satisfying them, and the conditions under which they arise. Using this model, a user simulator generates replies that adapt to unseen agent turns while remaining grounded in the recording. Across 89 real-world sessions, SWE-WhatIf generated the replies most similar to those of real users and matched the strongest baseline when sessions were rewritten. To test adaptation, we replay sessions with agents instructed to avoid or repeat actions that the recorded user pushed back on. SWE-WhatIf produced the highest win rate for avoiding these actions (66.3%), significantly above chance. We further demonstrate its utility by ranking five LLMs as coding agents, where the highest-ranked model depended on how users specified and developed their intents, and a study with 16 users, where replaying their own sessions changed 14 participants' rankings and informed their future agent use.
