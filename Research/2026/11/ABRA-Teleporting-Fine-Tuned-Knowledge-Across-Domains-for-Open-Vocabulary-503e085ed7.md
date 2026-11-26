---
title: "ABRA: Teleporting Fine-Tuned Knowledge Across Domains for Open-Vocabulary Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.12409"
tags: ["ABRA", "开放词汇检测", "域迁移"]
---

# ABRA: Teleporting Fine-Tuned Knowledge Across Domains for Open-Vocabulary Object Detection

提出ABRA将对齐基向量重定位，把源域类别知识迁移到无标注目标域检测。

[阅读原文](https://arxiv.org/abs/2603.12409)

## 内容

arXiv:2603.12409v3 Announce Type: replace
Abstract: Although recent Open-Vocabulary Object Detection architectures, such as Grounding DINO, demonstrate strong zero-shot capabilities, their performance degrades significantly under domain shifts. Moreover, many domains of practical interest, such as nighttime or foggy scenes, lack large annotated datasets, preventing direct fine-tuning. In this paper, we introduce Aligned Basis Relocation for Adaptation (ABRA), a method that transfers class-specific detection knowledge from a labeled source domain to a target domain where these classes have no annotations, and no images are selected for them. ABRA decouples a detector into class-agnostic domain experts, obtained through Objectification, and class-specific residuals learned on top of them, and projects each source residual onto the singular subspaces of the target domain expert, without training. Extensive experiments across challenging domain shifts demonstrate that ABRA successfully teleports class-level specialization under multiple adverse conditions. Our code is available on GitHub.
