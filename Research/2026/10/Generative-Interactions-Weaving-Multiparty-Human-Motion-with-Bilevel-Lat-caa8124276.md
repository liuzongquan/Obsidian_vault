---
title: "Generative Interactions: Weaving Multiparty Human Motion with Bilevel Latent Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.37708"
tags: ["BRAID", "多人动作", "双层潜变量"]
---

# Generative Interactions: Weaving Multiparty Human Motion with Bilevel Latent Dynamics

提出BRAID，用组级与个体级潜变量生成多人交互动作并支持部分观测。

[阅读原文](https://arxiv.org/abs/2609.37708)

## 内容

arXiv:2609.37708v2 Announce Type: replace
Abstract: Human social behaviour is not a collection of independent motions, but a jointly organised process in which group dynamics and individual variation continuously shape one another. Yet existing social motion models often prioritise plausible trajectories while leaving interaction state implicit, limiting their ability to transfer across groups, tasks, and partial-observation regimes. To address this gap, we introduce Bilevel Representations for Agent Interaction Dynamics (BRAID), a hierarchical sequential latent-variable model for generative multi-person interaction. BRAID explicitly formulates social motion generation as a meta-transfer learning problem: shared interaction priors are learned across datasets and adapted through arbitrary context sets of observed people and joints. The model represents each scene through a group-level latent state that captures shared interaction dynamics and person-level latent states that capture individual behaviour conditioned on the evolving group context. This modelling choice enables coherent generation under full, sparse, or partial observations while exposing compact social-state vectors that can serve as an interface for downstream embodied-agent systems. We evaluate BRAID under a unified SMPL-based representation on social forecasting, tracking and in-filling, and response generation, using metrics that assess not only reconstruction accuracy but also realism, diversity, temporal alignment, and interpersonal coordination. We further analyse the hierarchical latent space, showing that it captures separable group- and individual-level structure.
