---
title: "Learning World Models through Contrastive Identification of Actions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32776"
tags: ["CIA", "世界模型", "逆动力学"]
---

# Learning World Models through Contrastive Identification of Actions

提出动作对比识别CIA，在历史条件行为提议的候选中识别实际动作作为辅助监督，在五个视觉控制基准上提升规划成功率且不改动规划器。

[阅读原文](https://arxiv.org/abs/2611.32776)

## 内容

arXiv:2611.32776v3 Announce Type: replace
Abstract: Latent world models enable goal-directed planning from offline visual data, but prediction alone does not specify which action-related distinctions their representations should preserve. Inverse dynamics provides auxiliary supervision, yet squared-error action regression rewards additional information only through changes in the conditional action mean. We propose Contrastive Identification of Actions (CIA), which identifies the executed action among alternatives sampled from a history-conditioned behavior proposal. Comparing actions plausible in the same context targets information supplied by the next latent beyond history. Under exact behavior matching, we show that CIA can reward action information that leaves optimal inverse-regression error unchanged, and verify this distinction through a controlled learning example. CIA achieves higher planner-averaged mean success than the base world model and a regression inverse-dynamics baseline across five visual control benchmarks, without modifying the planner.
