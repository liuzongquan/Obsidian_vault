---
title: "Memory Without Curation: Learning Multi-Stream Latent Memory for Robot Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14406"
tags: ["IMPRINT", "潜记忆", "VLA"]
---

# Memory Without Curation: Learning Multi-Stream Latent Memory for Robot Policies

提出策略无关的潜记忆框架IMPRINT，多流压缩并在推理时增量更新，两阶段训练避免捷径学习，在仿真与真实记忆任务上较基础VLA平均成功率提升至少26%且延迟最低。

[阅读原文](https://arxiv.org/abs/2610.14406)

## 内容

arXiv:2610.14406v1 Announce Type: cross
Abstract: It is widely appreciated that robotic policies require long-term memory to perform complex tasks. However, directly conditioning policies on all past observations leaves policy learning susceptible to learning spurious shortcuts, and introduces large latency at policy deployment. As such, today's memory-augmented policies curate what to remember, either by retaining only recent frames, selected keyframes, or textual summaries, or by learning latent representations of the visual stream alone. In this work, we propose an alternative approach IMPRINT, a policy-agnostic latent memory framework that augments vision-language-action (VLA) models with multi-stream memory without explicitly constraining what the policy should remember. IMPRINT compresses different streams into a latent memory that is updated incrementally at inference, enabling low latency. To avoid shortcut learning, IMPRINT adopts a two-stage training procedure, first supervising memory to reconstruct multiple streams (observations, actions, proprioception) of past information, as well as estimate current task progress, followed by end-to-end finetuning, jointly with the policy, on action prediction. Across both simulation and real-world tasks demanding memory, IMPRINT improves average success over the base VLA by at least 26%, outperforming popular alternatives, and maintaining lowest inference latency among memory-augmented VLAs. Through careful ablations, we demonstrate the utility of incorporating diverse information streams into robotic memory, validating the advantages of foregoing history curation. Project website: https://yilin-wu98.github.io/imprint\_website/.
