---
title: "Axion 1.0: Open Agent Foundation Models, Simplified"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03233"
tags: ["Axion 1.0", "Agent基座模型", "三阶段训练"]
---

# Axion 1.0: Open Agent Foundation Models, Simplified

提出全开放Agent基座模型Axion 1.0，仅用两阶段SFT加强化学习训练，并公开数据构建与训练代码。

[阅读原文](https://arxiv.org/abs/2611.03233)

## 内容

arXiv:2611.03233v2 Announce Type: replace
Abstract: We introduce Axion 1.0, a fully open agent foundation model that combines strong and broad agentic capabilities with a remarkably simple training recipe. Axion 1.0 is trained in only three stages: two lightweight supervised fine-tuning stages followed by reinforcement learning, without dedicated mid-training, direct preference optimization (DPO), or on-policy distillation (OPD). The first SFT stage develops strong self-contained reasoning through model-aware data construction, where we synthesize challenging problems and adversarially strengthen them based on the base model's own successful solution strategies. The second stage extends these capabilities to tool-dependent reasoning through a scalable pipeline for constructing diverse and automatically verifiable tasks grounded in real-world data sources and deterministic computation. Finally, reinforcement learning further strengthens long-horizon reasoning and interaction with external tools and environments. Despite this compact training recipe, Axion 1.0 achieves strong performance across a broad suite of agentic benchmarks and is competitive with leading commercial models on several of them. Equally importantly, Axion 1.0 is open beyond model weights: we release the complete recipe, including data construction, generation, filtering, verification, prompts, and training code, enabling the entire development process to be reproduced and extended. Axion 1.0 demonstrates that strong agent foundation models can be both open and simple, offering a practical and reproducible path toward advancing open agentic intelligence.
