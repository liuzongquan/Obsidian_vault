---
title: "CP-MOPD: Consensus Policy-Guided Multimodal Multi-Expert On-Policy Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01698"
tags: ["CP-MOPD", "多教师蒸馏", "多模态"]
---

# CP-MOPD: Consensus Policy-Guided Multimodal Multi-Expert On-Policy Distillation

提出共识策略引导的多专家在线蒸馏CP-MOPD，按专家对齐与跨专家一致性筛选token监督；在Qwen3-VL上提升视觉STEM与细粒度感知。

[阅读原文](https://arxiv.org/abs/2612.01698)

## 内容

arXiv:2612.01698v1 Announce Type: new
Abstract: Multi-Teacher On-Policy Distillation (MOPD) transfers knowledge through supervision from domain experts on student-generated trajectories, but unreliable teacher guidance and policy conflicts among experts may hinder effective cross-domain capability integration. To address these challenges, we propose Consensus Policy-Guided Multi-Expert On-Policy Distillation (CP-MOPD), combining expertise-aware dynamic teacher selection with consensus-guided token masking. At each token position, CP-MOPD selects the expert with the strongest alignment between its expertise and teaching directions, while filtering supervision based on cross-expert teaching consistency and positive expertise alignment. This enables different experts to supervise interleaved tokens within the same student-generated trajectory, facilitating fine-grained cross-domain knowledge transfer. To validate our method, we construct two MLLM teachers specializing in global visual reasoning for STEM tasks and local detail recognition for fine-grained perception, respectively, enhanced with recoverable privileged visual information. Experiments on Qwen3-VL-4B and Qwen3-VL-8B demonstrate consistent improvements over their base models in visual STEM reasoning, fine-grained visual perception, and general visual understanding. Further analysis shows that distillation performance improves even when approximately 60% of token-level supervision is masked, highlighting the importance of supervision quality in multi-teacher on-policy distillation.
