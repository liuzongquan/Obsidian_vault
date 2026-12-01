---
title: "Beyond Binary Preferences: Graded Preference Optimization for Limb-Motion Captioning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.36628"
tags: ["GM-DPO", "肢体动作描述", "偏好优化"]
---

# Beyond Binary Preferences: Graded Preference Optimization for Limb-Motion Captioning

发布FlexBench基准并提出分级偏好优化GM-DPO，对严重动作错误给予更大惩罚，在Qwen3-8B上加权幻觉率比DPO降低21.3%。

[阅读原文](https://arxiv.org/abs/2609.36628)

## 内容

arXiv:2609.36628v2 Announce Type: replace
Abstract: Vision-Language Models (VLMs) can generate rich video captions, yet often misidentify which person performs an action or which limb is involved, particularly across camera cuts. Improving these details requires evaluation and training that distinguish missing information from incorrect assertions. We introduce FlexBench, a benchmark spanning 3,105 shots and 18,161 evaluation queries, with human-verified identities and systematic per-person coverage of fine-grained limb actions and states. Its reference-derived checklists support automated assessment of complete captions in their person and shot contexts. Our Graded Physical Alignment score (GPA) awards credit for correct content and deducts points for incorrect or fabricated actions, making these errors explicit in the aggregate score. Building on this rubric, we propose Graded Margin Direct Preference Optimization (GM-DPO), which assigns stronger preference margins and greater training weight to more severe action errors. Across three VLM backbones, GM-DPO achieves the highest substantive-action and GPA scores among the evaluated preference objectives, improving GPA over DPO by 2.02-3.40 points. On Qwen3-8B, it reduces the weighted hallucination rate by 21.3% relative to DPO. These gains accompany sustained long-form output, improved shot structure, and competitive performance on three additional multimodal benchmarks.
