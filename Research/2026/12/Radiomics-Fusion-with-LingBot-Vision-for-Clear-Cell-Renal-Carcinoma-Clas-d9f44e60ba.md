---
title: "Radiomics Fusion with LingBot-Vision for Clear Cell Renal Carcinoma Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05585"
tags: ["LingBot-Vision", "影像组学", "肾癌分类"]
---

# Radiomics Fusion with LingBot-Vision for Clear Cell Renal Carcinoma Classification

评估影像组学补充冻结LingBot-Vision特征用于肾癌CT分类，内部AUC提升至0.801。

[阅读原文](https://arxiv.org/abs/2612.05585)

## 内容

arXiv:2612.05585v1 Announce Type: new
Abstract: We evaluated radiomics as a supplement to frozen LingBot-Vision features for CT classification of clear cell renal cell carcinoma against other renal histologies. Four configurations combined axial or multiplanar sampling with compact or full-dimensional descriptors, each with matched image-only and fusion classifiers trained using eight seeds. The cohorts included 237 training, 99 validation, 60 internal test and 111 external patients. Radiomics-only logistic regression and a frozen three-dimensional ResNet18 served as references. Radiomics increased mean area under the receiver operating characteristic curve (AUC) in all four configurations on both evaluation cohorts. Fusion using 36 multiplanar slices and full-dimensional features (MP36/raw) had the highest observed internal test AUC, 0.801 versus 0.735 without radiomics. Its external AUC was 0.855 versus 0.804. Average precision (AP) also favored MP36/raw concatenation over image-only LingBot on both cohorts, while scalar gating provided no consistent gain. Permutation showed that the combined classifier used both input branches, with greater dependence on image features. Radiomic attribution highlighted texture and intensity measurements. These findings support radiomics as a supplement to frozen LingBot features and connect the fusion score to quantifiable tumor appearance.
