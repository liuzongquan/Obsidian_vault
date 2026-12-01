---
title: "CorrMem: Visually Grounded Correction Memory for Guideline-Consistent Segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.02002"
tags: ["CorrMem", "修正记忆", "引导式分割"]
---

# CorrMem: Visually Grounded Correction Memory for Guideline-Consistent Segmentation

提出视觉锚定的修正记忆CorrMem，把过往纠错提炼为自然语言洞察并按局部视觉特征检索复用，分割指标提升1.5-2.1倍。

[阅读原文](https://arxiv.org/abs/2609.02002)

## 内容

arXiv:2609.02002v2 Announce Type: replace-cross
Abstract: Guideline-consistent segmentation requires following detailed textual labeling policies, such as "include a pedestrian's backpack in the mask, but exclude their wheeled suitcase." A multi-agent segmentation system that corrects such a guideline-specific mistake on one image should be able to avoid it on another. Yet existing refinement systems discard corrective feedback after each image, repeatedly spending computation to fix the same errors. We show that this feedback can become reusable guidance: local visual evidence can retrieve past corrections that improve predictions before refinement begins. We introduce CorrMem, a visually grounded correction memory that distills successful correction episodes into directive natural-language insights and anchors them to the image regions involved using patch-level visual features. When similar local content appears in a new image, dense patch matching retrieves the corresponding insights to guide the segmenting agent's first prediction. This shifts the system from correcting recurring errors to preventing them. Even before any refinement, CorrMem achieves mDice gains of 1.5x and 2.1x over the baseline's entire refinement loop on Waymo and Cityscapes, respectively. After refinement too, CorrMem outperforms the baseline across all reported metrics while using 2.6x and 1.9x fewer refinement steps. This shows that for agents making dense segmentation decisions, drawing on past experience grounded in local visual evidence can reduce recurring errors and the need for repeated refinement.
