---
title: "Function-Space Temporal Self-Distillation for Policy Optimization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19687"
tags: ["FSPO", "策略优化", "Olmo3-7B"]
---

# Function-Space Temporal Self-Distillation for Policy Optimization

提出函数空间策略优化FSPO，存储历史next-token分布作时间目标，推理与工具任务平均准确率提升约4个点，峰值显存从70GB降至56GB。

[阅读原文](https://arxiv.org/abs/2610.19687)

## 内容

arXiv:2610.19687v1 Announce Type: cross
Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) improves reasoning in language models, but scalar outcomes provide coarse supervision over response trajectories. Self-distillation offers denser token-level guidance by comparing an unassisted policy with a feedback-informed self-teacher, yet the teacher evolves with the student, creating unstable targets and motivating additional regularization. We introduce Function-Space Policy Optimization (FSPO), a single-policy framework that combines current privileged adaptation with function-space temporal consolidation. FSPO stores sparse historical next-token distributions as fixed temporal targets, providing temporal separation without maintaining a persistent teacher model. It further introduces privileged disagreement correction to explicitly suppress locally overvalued actions, reliability-adaptive grounding that strengthens reference supervision when self-generated evidence repeatedly fails, and quality and coverage-aware temporal memory that retains verified behaviors and improves privileged demonstrations. Across reasoning and tool-use benchmarks, FSPO achieves the highest average accuracy under a 5-hour training budget, improving over the strongest baseline by approximately 4% points on average while reducing peak memory from about 70 GB to 56 GB on Olmo3-7B-Instruct.
