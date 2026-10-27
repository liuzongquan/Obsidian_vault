---
title: "RSKD: Grounding Semantic Consistency in Driving VLMs via Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34689"
tags: ["RSKD", "知识蒸馏", "驾驶VLM"]
---

# RSKD: Grounding Semantic Consistency in Driving VLMs via Distillation

提出按语义一致性路由监督的蒸馏框架RSKD，在DrivingVQA与LingoQA上优于学生基线。

[阅读原文](https://arxiv.org/abs/2610.34689)

## 内容

arXiv:2610.34689v1 Announce Type: new
Abstract: Knowledge distillation can transfer large multimodal models to compact models for autonomous driving, but uniform token-level matching can dilute planning-relevant semantics and amplify teacher errors. We propose RSKD, a semantic-consistency-guided distillation framework that routes supervision according to both the task importance of an answer phrase and its semantic consistency with the teacher prediction. Task-critical semantic phrases are localized in the ground-truth answer, and a phrase-level consistency score controls the balance between Jensen--Shannon divergence (JSD) distillation and ground-truth supervision. Teacher information is emphasized only where it is semantically consistent, while semantically inconsistent phrases receive stronger ground-truth supervision. We evaluate RSKD on DrivingVQA, LingoQA, and MapLMv2. RSKD improves over the compared student-based baselines on DrivingVQA and LingoQA and remains competitive on MapLMv2.
