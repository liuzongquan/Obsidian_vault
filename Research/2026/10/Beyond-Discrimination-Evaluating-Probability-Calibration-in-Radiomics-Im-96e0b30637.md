---
title: "Beyond Discrimination: Evaluating Probability Calibration in Radiomics-Image Fusion for Renal Cell Carcinoma Classification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14151"
tags: ["放射组学融合", "概率校准", "肾细胞癌"]
---

# Beyond Discrimination: Evaluating Probability Calibration in Radiomics-Image Fusion for Renal Cell Carcinoma Classification

基于KiTS23的396例患者评估放射组学-图像融合模型，12组匹配对比中AUC与AP全部提升，Brier与NLL 11组改善，概率平均集成在四个模型族上同时改善区分度与校准。

[阅读原文](https://arxiv.org/abs/2610.14151)

## 内容

arXiv:2610.14151v1 Announce Type: cross
Abstract: Reliable probability estimates are important for the clinical interpretation of machine-learning classifiers, yet radiomics--image fusion models for renal cell carcinoma (RCC) are commonly evaluated primarily by discrimination. Using 396 patients from the KiTS23 dataset, we evaluated whether adding radiomics to four image-model families improved probabilistic performance in addition to discrimination. Seventeen individual models and four probability-average ensembles were assessed using discrimination, probability calibration, and proper scoring measures. Across 12 matched image-only versus fusion comparisons, AUC and AP improved in all 12, while Brier score and negative log likelihood (NLL) improved in 11 of 12 and expected calibration error (ECE) in eight of 12. The 3D MedVAE gated-fusion model achieved the strongest overall individual-model profile. Probability averaging across concatenation, cross-attention, and gated fusion produced favourable point estimates across all five primary metrics relative to image-only models in all four families, although paired-bootstrap support was stronger for Brier score and NLL than for ECE. These findings show that radiomics--image fusion can improve probabilistic prediction quality beyond discrimination, while calibration behaviour varies across image architectures and fusion strategies. We show that our proposed probability-average ensemble models improve discrimination and calibration simultaneously across all architectures in the study.
