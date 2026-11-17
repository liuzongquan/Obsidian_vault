---
title: "Which Mathematical Context Supports Target-Aligned Conjecture Generation? A Paired Ablation Study"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18621"
tags: ["数学猜想生成", "上下文消融", "定理生成"]
---

# Which Mathematical Context Supports Target-Aligned Conjecture Generation? A Paired Ablation Study

论文用61个定理的配对消融实验，分析哪些数学上下文组件支持目标对齐的猜想生成。

[阅读原文](https://arxiv.org/abs/2611.18621)

## 内容

arXiv:2611.18621v1 Announce Type: new
Abstract: Generating mathematical conjectures from natural-language context is challenging because theorem-relevant information is distributed across multiple forms of mathematical context, including definitions, objects, assumptions, and constructions. We study which of these contextual signals help a model recover the specific claim supported by the surrounding setup, using 61 main theorems from 12 papers across four mathematical domains. For each theorem, we redact the result and represent the remaining setup using six context components. A paired ablation design compares full context, six leave-one-out conditions, and six single-component conditions, yielding 793 generated conjectures. Context components were largely complementary: removing one component usually had little effect, whereas retaining only one substantially reduced expected-theorem alignment. Local Mathematical Objects provided the strongest standalone signal, while Structural Constraints and Conditions produced the largest alignment decrease when removed. These findings suggest that target-aligned conjecture generation depends on combining information that identifies relevant objects with information that constrains admissible claims.
