---
title: "ActMem: From Latent Memory Reasoning to Grounded Robotic Action"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25461"
tags: ["ActMem", "VLA", "潜在记忆CoT"]
---

# ActMem: From Latent Memory Reasoning to Grounded Robotic Action

提出ActMem解耦记忆推理与感知落地，RoboMemArena成功率71.1%，较最强基线高7.5个点。

[阅读原文](https://arxiv.org/abs/2611.25461)

## 内容

arXiv:2611.25461v1 Announce Type: new
Abstract: Vision-Language-Action (VLA) models have shown promising results in real-world long-horizon manipulation, where memory plays a crucial role.
However, existing memory-augmented VLAs either retrieve past observations without reasoning about what they imply, or reason over the full
history in a shared context where it crowds out current perception. Cognitive science treats them as distinct systems: memory reconstructs past
experience to decide what to do, while perception guides how to act. We therefore propose ActMem, an in-context memory framework that
decouples memory reasoning from perceptual grounding within a single vision-language backbone. Built on a vision-language model with native
video understanding, ActMem infers the current subtask from a timestamped interaction history and keeps the hidden states formed during this
inference as a Latent Memory Chain-of-Thought (Memory CoT), which conditions a flow-matching action expert. Perception Attention further lets
the expert attend directly to the current view. To keep inference fast under long histories, Efficient Memory CoT Inference reuses computation
across consecutive decisions without changing the output. ActMem achieves 71.1% task success and 80.8% completion success on RoboMemArena,
surpassing the strongest baseline by 7.5 and 8.7 percentage points, and 73.8% average success on MIKASA-Robo, the best among all compared
methods. In the real world, it reaches 68.8% average success on exogenous, endogenous, and traceless memory tasks, 10.0 percentage points above
the strongest memory-augmented VLA. Code and checkpoints will be released at https://github.com/LigphiDonk/ActMem and
https://huggingface.co/donk111/ActMem.
