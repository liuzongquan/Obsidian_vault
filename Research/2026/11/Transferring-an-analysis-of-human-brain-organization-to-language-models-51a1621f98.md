---
title: "Transferring an analysis of human brain organization to language models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24626"
tags: ["推理能力", "权重移植", "脑组织映射"]
---

# Transferring an analysis of human brain organization to language models

将脑皮层组织分析的扩散映射用于基座与推理模型的对比，定位可移植的推理相关层段，移植后数学推理提升且干扰小。

[阅读原文](https://arxiv.org/abs/2611.24626)

## 内容

arXiv:2611.24626v1 Announce Type: cross
Abstract: During human cortical development, functional systems become increasingly differentiated. We asked whether improved reasoning in language models involves a comparable regional reorganization. Applying diffusion-map embedding, used to characterize cortical organization, to matched base and reasoning-trained models from three families, we found broadly preserved gradient profiles with localized changes within a contiguous layer span. Grafting weights from these spans into instruction-tuned hosts improved mathematical reasoning on average, with gains rising with region overlap, while retaining more previously solved problems than grafts elsewhere. Across training, the span formed gradually during the early rise in performance, and grafts from intermediate stages helped. Grafts shifted most hosts partly towards their donors' behaviour and sometimes improved on problems the donors failed; the same analysis located a transferable span in a medical model. Together, these findings identify a reasoning-related region whose weights improve reasoning with low interference in the host's existing mathematical competence.
