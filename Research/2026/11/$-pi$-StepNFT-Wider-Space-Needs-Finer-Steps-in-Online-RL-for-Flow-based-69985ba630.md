---
title: "$\\pi$-StepNFT: Wider Space Needs Finer Steps in Online RL for Flow-based VLAs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.02083"
tags: ["π-StepNFT", "VLA", "在线强化学习"]
---

# $\pi$-StepNFT: Wider Space Needs Finer Steps in Online RL for Flow-based VLAs

提出流匹配VLA的步级在线RL框架π-StepNFT，LIBERO上π_0成功率从57.6%提升至92.0%。

[阅读原文](https://arxiv.org/abs/2603.02083)

## 内容

arXiv:2603.02083v3 Announce Type: replace-cross
Abstract: Flow-based vision-language-action (VLA) models have emerged as a powerful paradigm for embodied control, but multi-step denoising makes policy-gradient online reinforcement learning (RL) difficult because the final-action likelihood induced by the sampler is not directly tractable. We identify an exploration--supervision mismatch within the denoising trajectory, where stochastic differential equation (SDE) sampling explores a wider local stochastic transition space while supervision derived from the final denoised output does not directly use the adjacent transitions observed during sampling. We propose $\pi$-StepNFT (Step-wise Negative-aware Fine-Tuning), a flow-native online RL framework that couples wider stochastic exploration with finer step-wise supervision without computing the final-action likelihood. $\pi$-StepNFT treats observed SDE transitions as supervision units, using variance-normalized transition errors to rank mirrored positive and negative velocity branches and map rollout feedback to local velocity updates. On LIBERO, starting from shared few-shot SFT initializations, $\pi$-StepNFT raises average success from 57.6\% to 92.0\% for $\pi\_0$ and from 77.1\% to 94.0\% for $\pi\_{0.5}$. On ManiSkill, it achieves the highest reported mean success among the evaluated RL baselines on five test-only visual perturbations. Our project homepage is available at https://wangst0181.github.io/pi-StepNFT/.
