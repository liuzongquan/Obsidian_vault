---
title: "SEOYUN: Refusal-Inducing Exam Documents for AI-Glasses Pipelines"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26033"
tags: ["SEOYUN", "AI眼镜", "拒绝诱导"]
---

# SEOYUN: Refusal-Inducing Exam Documents for AI-Glasses Pipelines

提出AI眼镜考试文档拒绝诱导框架SEOYUN，给出威胁模型与评估协议，尚未报告模型性能。

[阅读原文](https://arxiv.org/abs/2611.26033)

## 内容

arXiv:2611.26033v1 Announce Type: new
Abstract: Camera-equipped glasses can convert an examination page into a query to a vision-language model (VLM). Device detection addresses possession; a complementary question is whether an examination document can reduce the usefulness of an unauthorized capture. We present SEOYUN, an application-specific framework for refusal-inducing exam documents, with optical and encoder-level interventions as extensions. We use reverse jailbreaking to describe the direction of the objective: inducing abstention rather than bypassing refusal. Refusal induction and defensive visual prompt injection already have precedents; our contribution is a threat model, analytical limits, and an evaluation protocol for examination use. We distinguish refusal from correct-answer leakage, show why removing an added dummy option is not itself a reduction in the original answer space, and derive a sampling comparison under explicitly stated camera assumptions. The protocol separates digital, simulated, and physical inputs and requires held-out evaluation after subject-specific selection. A local CSAT candidate corpus and rendering harness have been prepared, but this version reports no model-performance measurements, physical validation, or human-subject results. Accordingly, SEOYUN is a research framework, not a validated defense or a basis for allegations against individuals.
