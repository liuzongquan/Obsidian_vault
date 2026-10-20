---
title: "ALIGN: Aligning Condition Estimation and Expression in Advantage-Conditioned Behavior Cloning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26455"
tags: ["ALIGN", "行为克隆", "VLA策略"]
---

# ALIGN: Aligning Condition Estimation and Expression in Advantage-Conditioned Behavior Cloning

提出ALIGN，直接预测成对优势条件并经AdaRMS注入DiT动作专家，真实机器人任务成功率显著提升。

[阅读原文](https://arxiv.org/abs/2610.26455)

## 内容

arXiv:2610.26455v1 Announce Type: cross
Abstract: Human-collected robot manipulation data often mix successful behavior with retries, pauses, recoveries, and failures. Advantage-Conditioned Behavior Cloning (AC-BC) can exploit such mixed-quality data, but only if the conditioning signal is both accurately constructed from offline trajectories and effectively incorporated into the policy's action-vector-field prediction. Existing pipelines can weaken this signal by thresholding estimator-derived advantage scores into noisy conditions, and by routing conditions through prompts that weakly affect the action vector field. We introduce ALIGN, a condition-aligned AC-BC framework for vision-language-action policies. ALIGN directly predicts categorical pairwise conditions in the policy-facing label space and injects them into a DiT action expert through AdaRMS modulation fused with flow time. We evaluate ALIGN on deliberately mixed real-robot datasets for ARX X5 bowl stacking and Franka key hanging, each combining standard demonstrations with retry-heavy trajectories. ALIGN improves condition fidelity, strengthens conditional vector-field separability, and achieves 90.0% and 56.7% closed-loop success, compared with 56.7% and 33.3% for the strongest AC-BC baseline. These results indicate that aligning conditions from estimation to action prediction is an effective way to extract robust manipulation policies from data in which success, recovery and error coexist.
