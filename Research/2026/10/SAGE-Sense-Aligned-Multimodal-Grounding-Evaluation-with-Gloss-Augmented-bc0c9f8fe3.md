---
title: "SAGE: Sense-Aligned Multimodal Grounding Evaluation with Gloss-Augmented Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31838"
tags: ["SAGE", "多模态接地", "VWSD"]
---

# SAGE: Sense-Aligned Multimodal Grounding Evaluation with Gloss-Augmented Reasoning

提出统一的多模态词义接地评测基准SAGE与免训练释义增强推理GAR，Hits@1从65.90升至71.22。

[阅读原文](https://arxiv.org/abs/2610.31838)

## 内容

arXiv:2610.31838v1 Announce Type: new
Abstract: This paper introduces Sense-Aligned Grounding Evaluation (SAGE), a unified 10-candidate image-selection benchmark that reformulates VWSD, VerSe, and WikiDiverse into a shared term-centric protocol covering noun-, verb-, and entity-centered grounding. SAGE includes confusable hard negatives and a context-swapped VerSe diagnostic to probe target-term grounding beyond direct caption--image compatibility. We further propose Gloss-Augmented Reasoning (GAR), a training-free framework combining definition grounding with constraint-guided semantic verification. Experiments show that strong VWSD performance does not transfer uniformly across grounding settings. With Gemma3-12B, definition augmentation improves all three subsets, while constraint-guided reasoning improves VWSD and yields particularly strong gains on VerSe, but is less effective on WikiDiverse. Combining the two signals achieves the best macro-average performance, improving Hits@1 from 65.90 to 71.22. These results show that SAGE supports both unified evaluation and fine-grained analysis of explicit semantic reasoning across grounding settings.
