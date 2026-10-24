---
title: "The Imperfective Paradox in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.09373"
tags: ["未完成体悖论", "时体推理", "目的论偏置"]
---

# The Imperfective Paradox in Large Language Models

构建ImperfectiveNLI诊断集，发现开源模型存在目的论偏置，系统误判目标导向事件已完成。

[阅读原文](https://arxiv.org/abs/2601.09373)

## 内容

arXiv:2601.09373v3 Announce Type: replace
Abstract: Do Large Language Models (LLMs) genuinely grasp the compositional semantics of events, or do they rely on surface-level probabilistic heuristics? We investigate the Imperfective Paradox, a logical phenomenon where the past progressive aspect entails event realization for activities (e.g., running $\to$ ran) but not for accomplishments (e.g., building $\nrightarrow$ built). We introduce ImperfectiveNLI, a diagnostic dataset designed to probe this distinction across diverse semantic classes. Evaluating state-of-the-art open-weight models, we uncover a pervasive Teleological Bias: models systematically hallucinate completion for goal-oriented events, even overriding explicit textual cancellation. Prompting interventions partially reduce this bias but trigger a calibration crisis, causing models to incorrectly reject valid entailments for atelic verbs. Representational analyses further show that while internal embeddings often distinguish progressive from simple past forms, inference decisions are dominated by strong priors about goal attainment. Taken together, our findings indicate that these current open-weight LLMs operate as predictive narrative engines rather than faithful logical reasoners, and that resolving aspectual inference requires moving beyond prompting toward structurally grounded alignment.
