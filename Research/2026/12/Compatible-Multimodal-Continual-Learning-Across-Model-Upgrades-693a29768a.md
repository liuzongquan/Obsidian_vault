---
title: "Compatible Multimodal Continual Learning Across Model Upgrades"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05233"
tags: ["CoBe", "持续学习", "模型升级"]
---

# Compatible Multimodal Continual Learning Across Model Upgrades

提出CoBe，在新基座模型替换时用任务遗赠实现兼容持续学习，72配置中38次兼容替换。

[阅读原文](https://arxiv.org/abs/2612.05233)

## 内容

arXiv:2612.05233v1 Announce Type: new
Abstract: Continual learning systems are built to last, but their base models are not. As Multimodal Large Language Models improve, deployed systems must transfer acquired capabilities to new models without original task data. We introduce a new Continual Learning (CL) setting in which the base model is replaced mid-stream without past task data, and learning resumes. A successful upgrade achieves a compatible replacement: retaining acquired skills, improving general abilities over the old system, and outperforming the unadapted new model on prior tasks. Transferring knowledge at replacement time risks propagating the forgetting accumulated by the old model. To address this, we propose CoBe, which captures behavior when each task is learned, before it can be forgotten. After every task, CoBe writes a task bequest of web-retrieved images, generated questions, and model answers, storing no original examples. At replacement, training on bequests requires neither the retired model nor architectural correspondence. Across 72 configurations (three benchmarks, eight model upgrades, three CL methods), CoBe achieves 38 compatible replacements (vs. at most 10 for baselines) and outperforms the old system in 61 cases.
