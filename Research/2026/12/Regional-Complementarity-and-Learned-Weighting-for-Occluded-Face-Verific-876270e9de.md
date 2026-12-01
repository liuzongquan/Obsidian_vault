---
title: "Regional Complementarity and Learned Weighting for Occluded Face Verification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40008"
tags: ["遮挡人脸", "DINOv2", "LoRA融合"]
---

# Regional Complementarity and Learned Weighting for Occluded Face Verification

研究遮挡人脸验证中面部区域互补性，比较DINOv2多种融合，围眼LoRA在口罩数据最佳。

[阅读原文](https://arxiv.org/abs/2611.40008)

## 内容

arXiv:2611.40008v1 Announce Type: new
Abstract: We explore the complementary nature of different facial regions in occluded face verification. Multiple DINOv2 fusion approaches, including no fusion, fixed fusion, and learned fusion, were employed. Five model configurations were trained; frozen encoders with trained projection layers, full face LoRA, periocular LoRA, and dual branch models with equal fusion weights/learned fusion. All models were trained with three seeds on the identity-disjoint ROF training split (4405 of 6171 manifest images) and evaluated using frozen ROF, MFR2, and RMFRD verification protocols. The best performance for masked data was found in the periocular LoRA model (0.9221 $\pm$ 0.0046). For sunglasses, the best performance was with the fixed fusion approach (0.8950 $\pm$ 0.0021). Neutral data had the best performance in the learned fusion model (0.9458 $\pm$ 0.0026). With learned fusion, 0.9548 $\pm$ 0.0022 performance was achieved in 802 MFR2 pair comparisons after a known training-name overlap was excluded. Fixed fusion achieved best performance (0.7240 $\pm$ 0.0099) from 21798 RMFRD pair comparisons with exact content duplicates removed. When ensuring that the branches in the model were consistently trained, a varying weighted fusion does not guarantee performance gains over a constant weighted fusion. Validation-calibrated thresholds reveal shifts in test false acceptance rates that retrospective AUC summaries do not establish. Separate aligned-SFace and shared-crop SFace evaluations show sensitivity to preprocessing; their AUCs do not establish architectural superiority. Evidence of complementary data in different conditions is provided. We show that using learned fusion gates with high AUCs alone does not guarantee reliable performance in occluded verification.
