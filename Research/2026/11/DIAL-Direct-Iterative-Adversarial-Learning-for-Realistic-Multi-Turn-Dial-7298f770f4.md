---
title: "DIAL: Direct Iterative Adversarial Learning for Realistic Multi-Turn Dialogue Simulation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.20773"
tags: ["DIAL", "对抗学习", "用户模拟器"]
---

# DIAL: Direct Iterative Adversarial Learning for Realistic Multi-Turn Dialogue Simulation

用生成器-判别器迭代对抗训练提升多轮对话用户模拟器真实感，恢复词汇多样性并对齐失败率。

[阅读原文](https://arxiv.org/abs/2512.20773)

## 内容

arXiv:2512.20773v5 Announce Type: replace
Abstract: Realistic user simulation is crucial for training and evaluating multi-turn dialogue systems, yet creating simulators that accurately replicate human behavior remains a significant challenge. An effective simulator must expose the failure modes of the systems under evaluation. This work introduces Direct Iterative Adversarial Learning (DIAL), an adversarial framework that iteratively enhances user simulator realism through a competitive dynamic between a generator (user simulator) and a discriminator. When applied to mental health support, a domain characterized by diverse failure types and a critical dependence on realistic user behavior for failure detection, DIAL restores lexical diversity diminished by supervised fine-tuning and drastically reduces discriminator accuracy. The resulting simulator exhibits a strong correlation between simulated and real failure occurrence rates while maintaining low distributional divergence of failure modes. These findings indicate that DIAL is a promising method for developing realistic user simulators in multi-turn dialogue, facilitating reliable and cost-effective system evaluation prior to deployment.
