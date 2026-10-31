---
title: "EvoPS: Evolutionary Patch Selection for Whole Slide Image Analysis in Computational Pathology"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.07560"
tags: ["EvoPS", "全切片图像", "进化搜索"]
---

# EvoPS: Evolutionary Patch Selection for Whole Slide Image Analysis in Computational Pathology

提出EvoPS将WSI图块选择建模为多目标优化，减少90%以上训练图块嵌入并保持或提升F1。

[阅读原文](https://arxiv.org/abs/2511.07560)

## 内容

arXiv:2511.07560v2 Announce Type: replace-cross
Abstract: In computational pathology, the gigapixel scale of Whole-Slide Images (WSIs) necessitates their division into thousands of smaller patches. Analyzing these high-dimensional patch embeddings is computationally expensive and risks diluting key diagnostic signals with many uninformative patches. Existing patch selection methods often rely on random sampling or simple clustering heuristics and typically fail to explicitly manage the crucial trade-off between the number of selected patches and the accuracy of the resulting slide representation. To address this gap, we propose EvoPS (Evolutionary Patch Selection), a novel framework that formulates patch selection as a multi-objective optimization problem and leverages an evolutionary search to simultaneously minimize the number of selected patch embeddings and maximize the performance of a downstream similarity search task, generating a Pareto front of optimal trade-off solutions. We validated our framework across four major cancer cohorts from The Cancer Genome Atlas (TCGA) using five pretrained deep learning models to generate patch embeddings, including both supervised CNNs and large self-supervised foundation models. The results demonstrate that EvoPS can reduce the required number of training patch embeddings by over 90% while consistently maintaining or even improving the final classification F1-score compared to a baseline that uses all available patches' embeddings selected through a standard extraction pipeline. The EvoPS framework provides a robust and principled method for creating efficient, accurate, and interpretable WSI representations, empowering users to select an optimal balance between computational cost and diagnostic performance.
