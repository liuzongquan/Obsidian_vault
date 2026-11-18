---
title: "From Preference Data to Personalization: Tracing Sycophancy in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21650"
tags: ["谄媚", "偏好数据", "个性化"]
---

# From Preference Data to Personalization: Tracing Sycophancy in Large Language Models

提出有效性感知的谄媚评分器与3298条探针集，发现推理期个性化会提高不当认同。

[阅读原文](https://arxiv.org/abs/2611.21650)

## 内容

arXiv:2611.21650v1 Announce Type: cross
Abstract: Sycophancy in large language models is often measured as agreement with the user, yet agreement can be appropriate when the user's claim is valid, their preference is genuine, or their experience warrants acknowledgment. We study sycophancy as inappropriate agreement: validating a claim, preference, or self-assessment when the context calls for correction, qualification, or resistance. We introduce a validity-aware sycophancy grader and SycoDrift, a persona-targeted evaluation set of 3,298 validity-annotated probes with controlled annotations for user openness and stakes. We use this framework to analyze three sources of agreement pressure: human preference data, automated judge specification, and in-context personalization. First, preference for validating responses in human datasets (Chatbot Arena, HH-RLHF, Community Alignment) is weak and concentrated where agreement is often appropriate. Second, in a selected-value, single-model experiment, emphasized judge rubrics produce consistent but modest increases relative to paired suppressed rubrics, demonstrating a plausible mechanism for training-time amplification. Third, in off-policy evaluations across 14 models, inference-time personalization increases inappropriate agreement, with the largest effect from matched user profiles placed directly before the query.
