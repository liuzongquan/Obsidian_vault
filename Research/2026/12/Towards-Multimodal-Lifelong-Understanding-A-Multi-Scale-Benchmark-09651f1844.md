---
title: "Towards Multimodal Lifelong Understanding: A Multi-Scale Benchmark"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.05484"
tags: ["MM-Lifelong", "终身理解", "视频基准"]
---

# Towards Multimodal Lifelong Understanding: A Multi-Scale Benchmark

提出MM-Lifelong基准，含181.1小时视频和1289个跨日/周/月问题，评估多模态系统跨长期视频历史的连接与时间定位能力。

[阅读原文](https://arxiv.org/abs/2603.05484)

## 内容

arXiv:2603.05484v2 Announce Type: replace
Abstract: Multimodal systems can access increasingly long video histories, but their ability to connect observations of the same subject across days and months remains insufficiently evaluated. We formalize the Lifelong Horizon, distinguishing recorded duration from the physical temporal span of a persistent subject's history. To evaluate this setting, we introduce MM-Lifelong, a benchmark with 181.1 hours of video and 1289 questions across Day, Week, and Month scales. Its Month subset contains 105.6 hours of footage spanning 51 days. Every question is paired with manually annotated clue intervals. We evaluate answer quality and temporal grounding separately, using question-specific rubrics to accommodate valid alternative answers and partial correctness. Increasing the input budget yields uneven gains in answer quality for multimodal large language models (MLLMs). Among agents, answer quality and temporal grounding yield different rankings. Error analysis identifies lost answer-relevant details, confusion between event instances, and unresolved conflicting observations. These findings motivate memory systems that preserve event-specific evidence and verification that checks its support for the final answer.
