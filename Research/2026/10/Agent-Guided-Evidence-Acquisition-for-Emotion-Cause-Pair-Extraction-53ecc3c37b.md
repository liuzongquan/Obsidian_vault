---
title: "Agent-Guided Evidence Acquisition for Emotion-Cause Pair Extraction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14886"
tags: ["ECPE", "证据获取", "查询选择"]
---

# Agent-Guided Evidence Acquisition for Emotion-Cause Pair Extraction

研究Agent引导的证据获取用于情感-原因对抽取，10%查询率下F1提升2.64至3.88点。

[阅读原文](https://arxiv.org/abs/2610.14886)

## 内容

arXiv:2610.14886v1 Announce Type: new
Abstract: Emotion-Cause Pair Extraction (ECPE) requires identifying the causes associated with emotions expressed in a conversation. Accurate extraction can depend on evidence that is not initially available, making it important to decide when further information is worth acquiring. We study agent-guided evidence acquisition for ECPE, where a student agent selectively accesses expert judgments for borderline relations on both sides of its validation-selected F1 decision boundary and revises only queried predictions. Through controlled comparisons under different information-access conditions, we examine how delegation granularity, query selection, and response integration affect prediction quality. At a nominal 10% query rate, selective fusion improves mean pair F1 by 2.64-3.88 points over the student in our main experiments, reaching 65.14 on ECF and 49.74 on MEC4 across model families. Our analysis suggests that greater access does not always translate into better cause identification. These findings motivate acquisition strategies that consider both the relevance of newly available evidence and its effect on prediction revision, providing an empirical basis for more effective and efficient evidence acquisition in ECPE.
