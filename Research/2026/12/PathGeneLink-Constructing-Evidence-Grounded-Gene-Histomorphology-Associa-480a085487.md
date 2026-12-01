---
title: "PathGeneLink: Constructing Evidence-Grounded Gene-Histomorphology Associations toward Morphology-Grounded Evaluation of Virtual Molecular Predictions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38715"
tags: ["PathGeneLink", "基因-组织形态", "虚拟分子"]
---

# PathGeneLink: Constructing Evidence-Grounded Gene-Histomorphology Associations toward Morphology-Grounded Evaluation of Virtual Molecular Predictions

提出PathGeneLink构建证据锚定的基因表达-组织形态关系，用于虚拟分子预测的形态学评估。

[阅读原文](https://arxiv.org/abs/2611.38715)

## 内容

arXiv:2611.38715v1 Announce Type: new
Abstract: Virtual spatial-transcriptomics models that infer gene expression from H&E are typically evaluated using gene-wise correlation and related measures comparing predicted with measured expression. These metrics quantify molecular agreement, but they do not test whether a predicted molecular state is consistent with the H&E-visible morphology expected from prior biological knowledge. We introduce PathGeneLink, an evidence-grounded human-AI pipeline for constructing directional gene-expression-to-histomorphology relationships for morphology-grounded evaluation. PathGeneLink first generates candidate relationships between gene functional classes, expression states, and named histomorphology, grounds them in biomedical literature, verifies the supporting evidence, and subjects them to clinician review. Of 333 assumptions reviewed by clinicians across 33 morphology features, 256 were retained. PathGeneLink then links these reviewed assumptions to individual genes by checking whether the gene's own evidence supports the biological function described in the assumption. We validate this gene-specific linking step against a blinded expert-clinician review of 379 gene-assumption pairs spanning 12 genes. PathGeneLink reached 88.9% agreement with the clinician, with precision 0.77 and recall 0.83 on the evaluated pairs (Cohen's kappa = 0.72, 95% CI 0.64-0.80). PathGeneLink achieved the highest precision, recall, and kappa among the compared LLM conditions, with the largest improvement when the reviewed biological assumption was provided and a further numerical gain from gene evidence. These results support PathGeneLink as a scalable pipeline for constructing evidence-grounded gene-histomorphology knowledge, with the resulting knowledge intended for future morphology-grounded evaluation of virtual molecular predictions.
