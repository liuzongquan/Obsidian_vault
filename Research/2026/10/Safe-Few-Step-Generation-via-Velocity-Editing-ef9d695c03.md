---
title: "Safe Few-Step Generation via Velocity Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.23267"
tags: ["VESFlow", "流匹配安全", "速度编辑"]
---

# Safe Few-Step Generation via Velocity Editing

提出免训练VESFlow，通过贝叶斯分解编辑速度场，4步模型上攻击成功率大幅下降。

[阅读原文](https://arxiv.org/abs/2606.23267)

## 内容

arXiv:2606.23267v2 Announce Type: replace
Abstract: Flow matching has recently emerged as a strong paradigm for state-of-the-art text-to-image (T2I) generation, enabling high-quality generation with a small number of sampling steps. As these models are increasingly integrated into real-world applications, ensuring safety has become a critical requirement. However, adapting safety and concept removal methods to this new generation framework remains an open challenge. Specifically, prior methods largely rely on iterative trajectory steering across a number of denoising steps or on CLIP-centric prompt embedding manipulation. These design assumptions pose fundamental bottlenecks for safety in flow matching-based T2I generation, where limited sampling steps constrain iterative correction and modern context-aware text encoders diminish the effectiveness of embedding-level interventions. In this paper, we propose VESFlow, a training-free safety method tailored to flow matching, even with extremely few sampling steps. Leveraging the fact that flow matching models learn the marginal velocity (or average velocity in MeanFlow), we directly edit the velocity field via a Bayesian decomposition of the safe-conditional posterior. VESFlow steers the trajectory toward safe outputs while leaving the conditioning prompt unchanged. Building on the observation that VESFlow leaves outputs unchanged under benign prompts, we further introduce a risk score-based filtering that bypasses velocity editing to reduce computational cost while preserving benign prompt generation. Experimental results show that VESFlow removes the target concept, reducing the attack success rate for NudeNet to 15.2% on Ring-A-Bell and 7.5% on MMA-Diffusion on the 4-step MeanFlow model, while preserving fidelity on benign prompts.
