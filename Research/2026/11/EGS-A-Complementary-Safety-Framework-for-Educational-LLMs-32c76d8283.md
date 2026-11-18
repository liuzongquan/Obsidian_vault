---
title: "EGS: A Complementary Safety Framework for Educational LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22203"
tags: ["EGS", "教育LLM", "护栏系统"]
---

# EGS: A Complementary Safety Framework for Educational LLMs

提出模型无关的教育护栏框架EGS，通过查询分级、场景化教学引导与输出审核替代二元拒答，实验显示拒答质量与越狱鲁棒性提升。

[阅读原文](https://arxiv.org/abs/2611.22203)

## 内容

arXiv:2611.22203v1 Announce Type: cross
Abstract: Large Language Models (LLMs) offer strong potential for personalized education, but adolescent-facing deployment raises risks of toxic, biased, misleading, or developmentally inappropriate content. We argue that educational safety should move beyond binary refusal: student queries are often ambiguous or curiosity-driven, requiring contextual guidance rather than simple blocking. We introduce the Educational Guardrail System (EGS), a lightweight, model-agnostic runtime framework that complements intrinsic alignment through query moderation, scenario-aware pedagogical guidance, and response moderation. EGS triages inputs by risk level, redirects gray-zone queries with category-specific educational interventions, and audits outputs before delivery. Experiments across general and education-specific benchmarks show that EGS improves moderation performance, refusal quality, and jailbreak robustness across diverse LLMs. These findings suggest that defense-in-depth guardrails can strengthen safety while preserving the pedagogical utility required in educational LLMs. Our code and model weights will be publicly available to support community adoption.
