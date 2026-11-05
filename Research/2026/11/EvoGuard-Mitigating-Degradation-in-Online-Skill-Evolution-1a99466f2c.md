---
title: "EvoGuard: Mitigating Degradation in Online Skill Evolution"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06444"
tags: ["EvoGuard", "技能演化", "成对选择器"]
---

# EvoGuard: Mitigating Degradation in Online Skill Evolution

用成对技能选择器缓解在线技能退化，ALFWorld成功率提升11.0%，单次前向决策。

[阅读原文](https://arxiv.org/abs/2611.06444)

## 内容

arXiv:2611.06444v1 Announce Type: new
Abstract: Skills let language agents reuse experience across tasks as natural-language documents. Recent work evolves skills from interaction, but existing methods have limitations when skills evolve online. Prior methods update a skill offline from a batch of trajectories collected over many tasks. Some then adopt the new skill without any check, which can degrade the skill over time. Others keep it only if it improves performance on a held-out validation set, which is too slow and costly to run after every update. We introduce EvoGuard, a pairwise skill selector that mitigates skill degradation at low latency and cost. We first run the agent iteratively to build pools of skills and score each skill on a private test set to obtain utility labels. We pair the skills and use rejection sampling to keep only pairs with a clear utility gap. The selector is trained on the logits of two label tokens to pick the better skill. At deployment it decides in a single forward pass, which is significantly faster than evaluation on the private test set. Compared with adopting every new skill, EvoGuard improves success by 11.0% on ALFWorld, 5.9% on ScienceWorld, and 2.7% on LiveCodeBench.
