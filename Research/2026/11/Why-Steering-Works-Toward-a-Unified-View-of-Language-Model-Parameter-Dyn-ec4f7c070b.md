---
title: "Why Steering Works: Toward a Unified View of Language Model Parameter Dynamics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.02343"
tags: ["SPLIT", "偏好效用权衡", "激活干预"]
---

# Why Steering Works: Toward a Unified View of Language Model Parameter Dynamics

提出统一框架将微调、LoRA与激活干预视为动态权重更新，揭示偏好与效用权衡并提出SPLIT方法。

[阅读原文](https://arxiv.org/abs/2602.02343)

## 内容

arXiv:2602.02343v4 Announce Type: replace
Abstract: Methods for controlling large language models (LLMs), including local weight fine-tuning, LoRA-based adaptation, and activation-based interventions, are often studied in isolation, obscuring their connections and making comparison difficult. In this work, we present a unified view that frames these interventions as dynamic weight updates induced by a control signal, placing them within a single conceptual framework. Building on this view, we propose a unified preference-utility analysis that separates control effects into preference, defined as the tendency toward a target concept, and utility, defined as coherent and task-valid generation, and measures both on a shared log-odds scale using polarity-paired contrastive examples. Across methods, we observe a consistent trade-off between preference and utility: stronger control increases preference while predictably reducing utility. We further explain this behavior through an activation manifold perspective, in which control shifts representations along target-concept directions to enhance preference, while utility declines primarily when interventions push representations off the model's valid-generation manifold. Finally, we introduce a new steering approach SPLIT guided by this analysis that improves preference while better preserving utility. Code is available at https://github.com/zjunlp/EasyEdit/blob/main/examples/SPLIT.md.
