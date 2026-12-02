---
title: "HomePeace: A Family-Conflict AI Helper Built on a 4B Model Trained with RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02335"
tags: ["HomePeace", "非暴力沟通", "家庭冲突"]
---

# HomePeace: A Family-Conflict AI Helper Built on a 4B Model Trained with RL

用SFT与GRPO训练4B家庭冲突助手HomePeace，以模拟人物评估；安全转介漏报从5降至1，模拟结果从0.34升至0.53。

[阅读原文](https://arxiv.org/abs/2612.02335)

## 内容

arXiv:2612.02335v1 Announce Type: new
Abstract: We train a 4-billion-parameter open model to help people with everyday family friction. The helper's target behaviour is inspired by Nonviolent Communication (NVC). For example, in one simulation a parent says they exploded because their son was late again; underneath, they feel forgotten, because it was their birthday. The helper is trained to ask the right questions to infer the person's underlying need, help them recognise it, and then offer a concrete solution; missing a sign of danger carries a hard penalty. Everything is trained and evaluated against simulated people: Claude Haiku 5.5 plays a person with a hidden need, a conversational style and varying degrees of patience. We distil a 3,400-word Haiku prompt into Qwen3-4B with supervised fine-tuning (SFT), then run group relative policy optimisation (GRPO) against the simulated people, all on one laptop. Because an earlier GRPO run learnt to keep conversations pleasant but shallow, the final run's judge also sees the person's hidden facts and ranks each group of the model's conversations together with the teacher's. SFT did most of the work, raising the win rate against the teacher from 0.05 to 0.25, and RL then improved several of the metrics. On 132 held-out cases it missed 1 of 18 safety referrals against SFT's 5, the simulated person's outcome rose from 0.34 to 0.53, a blind judge comparing the two models' conversations directly preferred RL's (0.59), and the helper had less repetition and coddling. Its win rate against the teacher rose only modestly, to 0.28 (+0.03, within noise), and it still drew out fewer hidden facts than SFT (45% vs 58%), so part of the shortcut remains. We also describe how feedback from the first real users reshaped the environment, and a deployment that pairs the 4B with Haiku as a randomised comparison arm.
