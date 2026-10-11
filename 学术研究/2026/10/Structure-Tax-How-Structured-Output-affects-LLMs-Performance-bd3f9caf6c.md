---
title: "Structure Tax: How Structured Output affects LLMs Performance"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12056"
tags: ["结构化输出", "Schema设计", "推理顺序"]
---

# Structure Tax: How Structured Output affects LLMs Performance

研究发现结构化输出精度损失取决于schema设计，推理优先的字段顺序可持平或超过自由格式准确率。

[阅读原文](https://arxiv.org/abs/2610.12056)

## 内容

arXiv:2610.12056v1 Announce Type: new
Abstract: Deploying large language models in production often requires constraining outputs to structured formats such as JSON or XML, and prior work treats the resulting accuracy loss as an inherent `structure tax'. We re-examine this claim by evaluating a battery of models, datasets and schemas, measuring task accuracy, confidence calibration, and hidden-state geometry. The tax turns out to depend on schema design rather than on structure per se: reasoning-first field ordering matches or exceeds free-form accuracy, while answer-first ordering causes steep drops, particularly in smaller models. Format sensitivity scales inversely with a task's own structural constraints, and schemas that preserve reasoning order also improve calibration with CKA showing greater separability between correct and incorrect representations in middle transformer layers. Our findings indicate that properly designed structured formats can match or exceed free-form performance, reframing the critical question from `whether to structure' to `how to structure' for optimal reasoning preservation.
