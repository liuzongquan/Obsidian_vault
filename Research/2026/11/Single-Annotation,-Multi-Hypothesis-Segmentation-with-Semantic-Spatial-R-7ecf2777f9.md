---
title: "Single-Annotation, Multi-Hypothesis Segmentation with Semantic-Spatial Residual Banks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41069"
tags: ["SSRB", "多假设分割", "单标注"]
---

# Single-Annotation, Multi-Hypothesis Segmentation with Semantic-Spatial Residual Banks

提出冻结语义库并学习影像残差的语义-空间残差库，在单一标注约束下提升对留出人类标注掩码的覆盖。

[阅读原文](https://arxiv.org/abs/2610.41069)

## 内容

arXiv:2610.41069v1 Announce Type: new
Abstract: Multi-rater segmentation datasets show that a single image can admit several valid masks, yet most training sets expose only one annotation per image. We study single-annotation multi-hypothesis segmentation: each training image exposes one fixed mask, while the model must return a finite bank that covers held-out human annotations at test time. Our experiments reveal a representation tradeoff. Banks learned directly from images recover variations in local boundaries and extent but lose structural hypotheses, whereas frozen semantic features preserve structural grouping but underrepresent spatial variation. We introduce the Semantic-Spatial Residual Bank (SSRB), which freezes a semantic bank trained with balanced assignments and learns a residual from the image for each hypothesis. Across five medical endpoints, SSRB improves coverage of held-out masks at $K=8$ over a Probabilistic U-Net under the same one-mask constraint. On LIDC and LIDC-hard, it also produces substantially more distinct useful masks. On BSDS, it preserves the semantic bank's performance in grouping regions. Its advantage grows as more masks are returned, showing that residuals learned for corresponding heads improve coverage of local annotation variation while preserving how regions are grouped.
