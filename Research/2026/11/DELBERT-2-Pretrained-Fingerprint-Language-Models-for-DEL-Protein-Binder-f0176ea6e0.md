---
title: "DELBERT-2: Pretrained Fingerprint Language Models for DEL Protein Binder Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00281"
tags: ["DELBERT-2", "分子指纹", "蛋白质结合预测"]
---

# DELBERT-2: Pretrained Fingerprint Language Models for DEL Protein Binder Prediction

提出DELBERT-2指纹语言模型，在DEL蛋白结合预测中提升PR-AUC和NDCG@1000，顶级富集因子13.28。

[阅读原文](https://arxiv.org/abs/2611.00281)

## 内容

arXiv:2611.00281v1 Announce Type: cross
Abstract: We present DELBERT-2, a pretrained fingerprint language model that converts sparse molecular fingerprints into unified token sequences using a ModernBERT encoder trained with masked language modelling on 2.5M molecules from the AIRCHECK DEL corpus. We evaluate across six targets (WDR91, WDR12, SETDB1, PLCZ1, LRRK2, DCAF7) under three out-of-distribution (OOD) protocols: hierarchical cluster splits probe chemical novelty, library splits test cross-library transfer, and building-block splits assess compositional generalization. DELBERT-2 consistently improves PR-AUC and NDCG@1000 relative to LightGBM ensemble baselines and transformers trained from scratch, with the largest gains in stringent OOD regimes. DELBERT-2 achieves 13.28+/-3.72 enrichment factor at top-100 vs. 12.36+/-3.75 for no-pretraining (p=0.040), representing 7.4% improvement and 13x enrichment over random selection. These results demonstrate that fingerprint-centric self-supervised learning effectively improves hit prioritization under distribution shift, enabling practical DEL virtual screening. Code is available at \hyperlink{https://github.com/GenerativeDrugDiscovery/DELBERT-2}{DELBERT-2}.
