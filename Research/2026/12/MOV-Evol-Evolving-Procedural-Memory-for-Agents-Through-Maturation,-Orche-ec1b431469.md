---
title: "MOV-Evol: Evolving Procedural Memory for Agents Through Maturation, Orchestration, and Valuation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01258"
tags: ["MOV-Evol", "程序记忆", "ALFWorld"]
---

# MOV-Evol: Evolving Procedural Memory for Agents Through Maturation, Orchestration, and Valuation

提出MOV-Evol程序记忆演化框架，经成熟、编排与估值管理经验；在134个ALFWorld新游戏中用GLM-5.3解决130个。

[阅读原文](https://arxiv.org/abs/2612.01258)

## 内容

arXiv:2612.01258v1 Announce Type: new
Abstract: MOV-Evol's memory stores instructions the agent writes from its own experience and can consult on later tasks. One ALFWorld procedure for examining an object tells the agent to pick it up before turning on the desk lamp. During Maturation, the agent chooses which task records to combine and proposes when the resulting procedure applies. Its procedural memory keeps each procedure with the records it came from. Orchestration assigns roles to selected entries. Primary entries guide action, while supporting entries qualify instructions or flag unresolved conflicts. Offline Valuation assesses later uses of each exact version, discounting redundant positive evidence and tracking reuse quality and harm separately. On 134 unseen ALFWorld games, MOV-Evol solves 130 with GLM-5.3 and 123 with Qwen3.8 using frozen GLM-derived memories. With Qwen3.8, No Memory solves 101 games. Half of the 22-game difference comes from two-object tasks, where MOV-Evol solves 15 of 17 and No Memory solves four. Memento-Skills solves 122 games with the same actor. Only the comparison with No Memory clears the threshold after correction for five Qwen3.8 comparisons. Separate memory-removal and fixed-role ablations remain inconclusive. We compared Maturation with a one-pass control that wrote procedures directly from the same episodes. Maturation retained one more rule in five of six matched bank pairs (one tie, exact p = 0.0625). In a separate study, the actor received Maturation's placement procedure on all 12 unseen games and the control's on 10. Both agents solved all 12.
