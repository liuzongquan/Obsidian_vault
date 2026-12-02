---
title: "Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00656"
tags: ["视觉语言模型", "幻觉抑制", "对比学习"]
---

# Seeing Only What Exists: Visibility-Aware Contrastive Learning for Concept-Level Hallucination in Vision-Language Models

提出基于概念可见性分数的对比学习微调，减少CLIP类模型对不可见属性的幻觉。

[阅读原文](https://arxiv.org/abs/2612.00656)

## 内容

arXiv:2612.00656v1 Announce Type: cross
Abstract: Vision-Language Models (VLMs) such as CLIP achieve strong performance in zero-shot recognition, but often suffer from hallucination, assigning high confidence to visual attributes absent from the image. This issue arises because conventional contrastive learning optimizes only relative similarity between positive and negative pairs and does not explicitly penalize alignment with absent concepts. In this work, we propose a fine-tuning framework to mitigate hallucination in VLMs. Based on concept visibility scores predicted by a large vision-language model (LVLM), we introduce a contrastive learning objective with soft concept visibility that aligns image embeddings with visually supported concepts while suppressing responses to likely invisible ones. Experiments on CUB and Oxford-IIIT Pet show that the proposed method effectively reduces hallucinated attributes while improving classification performance.
