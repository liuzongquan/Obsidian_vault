---
title: "RRM-GPT: A Framework and Vision for Radio Resource Management Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.04296"
tags: ["RRM-GPT", "无线资源管理", "5G NR"]
---

# RRM-GPT: A Framework and Vision for Radio Resource Management Foundation Models

提出自回归RRM-GPT框架，将无线资源管理决策按字段逐项生成，在5G NR案例中生成完整调度授权并零适配迁移。

[阅读原文](https://arxiv.org/abs/2610.04296)

## 内容

arXiv:2610.04296v2 Announce Type: replace-cross
Abstract: Learning-based models for radio resource management (RRM) are typically built for a single function and deployment, so each new setting repeats the development pipeline. RRM decisions, however, share a common structure: each is assembled from interdependent fields, defined by the standard, whose values are selected in view of the network state. We propose RRM-GPT, an autoregressive framework for RRM foundation models that generate these decisions as a language model generates text. An encoder maps heterogeneous network observations into a common token representation, and a decoder emits the decision one field at a time, each conditioned on the network state and the fields already committed. Pretraining on unannotated network logs teaches the model what makes a decision valid and how controllers choose among valid decisions; post-training then adapts it to deployment-specific operator objectives through imitation or reinforcement learning. The framework targets two forms of reuse: a function-specific model reused across deployments, and a model shared across RRM functions that generates their interdependent decisions as one sequence. In a 5G New Radio (NR) case study, we demonstrate that a single model generates complete scheduling grants spanning user selection, timing, link adaptation, resource allocation, and control signaling. The model captures dependencies among grant fields and transfers learned behavior to an unseen scenario without adaptation.
