---
title: "Reason or Recite: Complementary Specialists with an LLM Judge for Traffic Anomaly Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34993"
tags: ["RoR", "交通异常", "AI City"]
---

# Reason or Recite: Complementary Specialists with an LLM Judge for Traffic Anomaly Reasoning

双专家加LLM裁判方案，在2026 AI City交通异常推理解读中登顶，得分0.6788。

[阅读原文](https://arxiv.org/abs/2610.34993)

## 内容

arXiv:2610.34993v1 Announce Type: cross
Abstract: Road anomalies such as collisions, violations, and sudden hazards demand more from video understanding than detection: a practical system must verify what happened, describe the scene, and explain the cause. We find these competences pull in opposite directions for vision-language models: closed-form questions reward precise, evidence-grounded reasoning, while open-ended answers are scored by similarity to reference text, where matching the annotation style matters as much as reasoning correctly. We present Reason-or-Recite (RoR), a two-specialist framework for the Traffic Anomaly Reasoning track of the 2026 AI City Challenge. RoR (1) rewrites the official chain-of-thought annotations into a structured, temporally grounded schema and LoRA-tunes a 9B vision-language model on the enhanced traces; (2) fine-tunes a 4-bit-quantized 27B model on answers alone, absorbing the annotation style; and (3) selects between the two candidates per question with a training-free LLM judge. RoR ranks first on the in-domain leaderboard with mean score 0.6788.
