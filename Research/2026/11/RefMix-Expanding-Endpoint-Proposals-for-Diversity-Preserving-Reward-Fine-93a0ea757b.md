---
title: "RefMix: Expanding Endpoint Proposals for Diversity-Preserving Reward Fine-Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33957"
tags: ["RefMix", "多样性", "奖励微调"]
---

# RefMix: Expanding Endpoint Proposals for Diversity-Preserving Reward Fine-Tuning

提出RefMix参考辅助端点提议，缓解在线前向匹配奖励微调的多样性坍塌，在保持奖励下最高提升44%多样性。

[阅读原文](https://arxiv.org/abs/2611.33957)

## 内容

arXiv:2611.33957v1 Announce Type: cross
Abstract: Online forward matching aligns flow-based generative models by repeatedly generating, rewarding, and fitting model-produced endpoints. However, this behavior creates an on-policy feedback loop: as high-reward modes become increasingly favored, alternative modes become less likely to appear in subsequent training pools, progressively reducing visual diversity. We introduce RefMix, a reference-assisted endpoint proposal strategy that addresses this limitation by injecting alternative candidates into the training pool while retaining the original task reward and forward matching objective. In particular, RefMix uses a reference model during early high-noise steps to expose alternative visual modes, followed by the current reward-tuned model for endpoint completion. Across state-of-the-art online forward matching methods, RefMix consistently improves visual diversity while preserving task reward performance. Controlled inference experiments further demonstrate that training-time endpoint exposure is critical to improve reward--diversity trade-offs, beyond the impact of reference-assisted inference. By rethinking how training endpoints are proposed, RefMix achieves up to 44% higher diversity over forward matching baselines at comparable reward levels.
