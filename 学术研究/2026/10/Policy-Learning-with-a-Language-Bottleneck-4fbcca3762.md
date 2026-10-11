---
title: "Policy Learning with a Language Bottleneck"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2405.04118"
tags: ["PLLB", "语言瓶颈", "策略学习"]
---

# Policy Learning with a Language Bottleneck

提出语言瓶颈策略学习PLLB，让Agent生成语言规则指导策略学习，提升可解释性与人机协作。

[阅读原文](https://arxiv.org/abs/2405.04118)

## 内容

arXiv:2405.04118v4 Announce Type: replace-cross
Abstract: Modern AI systems such as self-driving cars and game-playing agents can achieve superhuman performance, but often lack human-like generalization, interpretability, and inter-operability with human users. Inspired by the rich interactions between language and decision-making in humans, we introduce Policy Learning with a Language Bottleneck (PLLB), a framework enabling AI agents to generate linguistic rules that capture the high-level strategies underlying rewarding behaviors. PLLB alternates between a \*rule generation\* step guided by language models, and an \*update\* step where agents learn new policies guided by rules, even when a rule is insufficient to describe an entire complex policy. Across five diverse tasks, including a two-player signaling game, maze navigation, image reconstruction, and robot grasp planning, we show that PLLB agents are not only able to learn more interpretable and generalizable behaviors, but can also share the learned rules with human users, enabling more effective human-AI coordination. We provide source code for our experiments at https://github.com/meghabyte/bottleneck .
