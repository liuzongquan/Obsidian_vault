---
title: "MOER: Mix-Policy Optimization under Expert Prefix Guidance with Selective Rollback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30873"
tags: ["MOER", "混合策略优化", "选择性回滚"]
---

# MOER: Mix-Policy Optimization under Expert Prefix Guidance with Selective Rollback

提出MOER混合策略优化框架，注入衰减的专家思维链前缀并用选择性回滚保证轨迹正确性，数学与通用推理平均分最高。

[阅读原文](https://arxiv.org/abs/2610.30873)

## 内容

arXiv:2610.30873v1 Announce Type: cross
Abstract: Mix-policy optimization incorporates off-policy expert data into the reinforcement learning (RL) loop to transcend the capability boundary of on-policy RL. However, existing methods either provide static full-trace guidance that suppresses self-exploration, or adopt expert prefix guidance without correctness guarantees, leading to suboptimal performance or even training collapse. In this paper, we propose MOER, a mix-policy optimization framework that harmonizes expert guidance with self-exploration. MOER injects a decaying expert chain-of-thought prefix into the prompt and lets the model complete the remaining reasoning, with the prefix length progressively annealed to encourage self-exploration. A selective rollback mechanism replaces failed completions with the original full expert trace, guaranteeing the correctness of every off-policy trajectory. Furthermore, a harmonized mix-policy objective optimizes on-policy tokens with a GRPO loss while supervising both expert prefix and completion tokens with a trust-region SFT loss, substantially stabilizing training. Extensive experiments show that MOER achieves the highest average scores in mathematical and general domain reasoning tasks, outperforming all basic and mix-policy baselines, and generalizes consistently across diverse tasks, model scales, and base model categories. Codes are available at https://github.com/CityU-MLO/MOER.
