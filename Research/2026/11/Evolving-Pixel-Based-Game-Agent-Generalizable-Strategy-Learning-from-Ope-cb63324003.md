---
title: "Evolving Pixel-Based Game Agent: Generalizable Strategy Learning from Open-World Exploration"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36945"
tags: ["EPGA", "像素游戏智能体", "文明V"]
---

# Evolving Pixel-Based Game Agent: Generalizable Strategy Learning from Open-World Exploration

提出EPGA，仅从原始像素在开放策略游戏中自主学习，通过结构化记忆、持续物体发现与过程追踪，在杀戮尖塔与文明V超越依赖人工先验的基线。

[阅读原文](https://arxiv.org/abs/2611.36945)

## 内容

arXiv:2611.36945v1 Announce Type: new
Abstract: Enabling agents to autonomously master complex, open-ended environments with minimal human preparation is a critical step toward general-purpose agents. However, existing approaches often rely on labor-intensive task-specific priors, e.g., manually annotating interactive elements, predefining action spaces, or engineering rewards and workflows, which become brittle as game rules, units, or UI evolve over time, especially in strategy games with large, dynamic state spaces. To eliminate this dependency, we propose the Evolving Pixel-Based Game Agent (EPGA), a framework that enables autonomous learning in complex, open-ended strategy games directly from raw pixels. EPGA continuously builds and updates its understanding of the game by discovering interactive elements, maintaining contextual and experiential memory, tracking long-horizon game progress, and adaptively refining its action strategy. These capabilities are realized through four synergistic components: structured memory for contextual recall and experience generalization, con- tinual object discovery for identifying novel interactive elements, confidence-guided action updating for balancing exploration and exploitation, and game-process tracking for phase-aware planning over extended horizons. Experiments on two challenging strategy games, i.e., Slay the Spire and Civilization V, demonstrate that EPGA consistently outperforms strong baselines that rely on manually curated task-specific priors, achieving a top in-game score of 109 in Slay the Spire, while maintaining an execution- responsive rate above 98.73%. Moreover, EPGA exhibits robust adaptation to unseen games and sustained learning in non- stationary environments, demonstrating its potential as a scalable paradigm for long-horizon autonomous agents.
