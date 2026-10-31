---
title: "Where Do We (Not) Need Temporal Context in Low-Resource Video Task Adaptation?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.03837"
tags: ["视频PEFT", "时序上下文", "低资源适配"]
---

# Where Do We (Not) Need Temporal Context in Low-Resource Video Task Adaptation?

系统比较视频理解中PEFT与探针策略，分析时序上下文在骨干、PEFT与探针间的分配。

[阅读原文](https://arxiv.org/abs/2606.03837)

## 内容

arXiv:2606.03837v2 Announce Type: replace
Abstract: Parameter-efficient finetuning (PEFT) and probing enable adaptation of foundation models using only a small number of trainable parameters. This makes these techniques attractive for video understanding where annotation and computation are expensive. However, video PEFT has focused on adapting image-pretrained models, while standard PEFT methods can also be applied to video representations. These settings are rarely compared and both confine temporal reasoning to a single component of the model, leaving open how temporal context should be distributed across backbone, PEFT, and probe. In this work, we provide a systematic study of model adaptation strategies for video understanding. We evaluate methods across appearance-focused, motion-focused and spatially dense settings, with a particular emphasis on scenarios with limited data where parameter efficiency is most beneficial. Our results provide new insights into PEFT and probing across task types and demonstrate the importance of temporal context allocation for effective video adaptation.
