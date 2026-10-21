---
title: "SAPD: Learning from Agent Experience without Environment Interaction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27847"
tags: ["SAPD", "离线蒸馏", "步级优势"]
---

# SAPD: Learning from Agent Experience without Environment Interaction

SAPD用相对步级优势对离线轨迹做on-policy蒸馏，无需环境交互，训练步速提升至少4.7倍。

[阅读原文](https://arxiv.org/abs/2610.27847)

## 内容

arXiv:2610.27847v1 Announce Type: new
Abstract: Scaling the training of Large Language Model (LLM) agents typically requires a large collection of executable environments, whose construction, maintenance, and operation constrain the expansion of training experience. Existing offline trajectories offer an opportunity to reuse interaction experience, yet effectively refining the current policy without revisiting these environments remains challenging: supervised fine-tuning (SFT) can lead to catastrophic forgetting, while online reinforcement learning requires real-time interaction with the environment. To address this challenge, we propose Step-Advantage Policy Distillation (SAPD), a method for learning from offline trajectories using relative step advantages. SAPD decomposes multi-turn trajectories into individual decision contexts for on-policy distillation, allowing the student to generate responses conditioned on recorded histories, and introduces relative step advantage signals to stabilize training. The entire process requires neither new environment observations nor additional multi-turn interactions. Experiments on ALFWorld, WebShop, and Search-based QA show that SAPD improves performance across different teacher configurations, mitigates catastrophic forgetting compared with SFT, and runs at least $4.7\times$ faster per training step than online OPD. We will release our code soon.
