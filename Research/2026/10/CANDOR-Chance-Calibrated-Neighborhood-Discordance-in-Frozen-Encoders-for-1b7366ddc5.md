---
title: "CANDOR: Chance-Calibrated Neighborhood Discordance in Frozen Encoders for Medical Imaging"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.18451"
tags: ["CANDOR", "冻结编码器", "医学影像"]
---

# CANDOR: Chance-Calibrated Neighborhood Discordance in Frozen Encoders for Medical Imaging

提出无需训练分类头的指标CANDOR，以近邻不一致率衡量冻结医学影像编码器的特征可分性，覆盖22个编码器、60万余张图像。

[阅读原文](https://arxiv.org/abs/2607.18451)

## 内容

arXiv:2607.18451v4 Announce Type: replace-cross
Abstract: In medical imaging, one frozen foundation encoder is often reused for many tasks. The encoder is usually chosen by the area under the receiver operating characteristic curve (AUROC) of a head trained on its features. The AUROC does not measure whether the encoder separates positive from negative images in its feature space. Chance-calibrated neighborhood discordance (CANDOR) measures this separation without training a head. Among images acquired the same way, a positive image is discordant when its k nearest negatives are more similar to it on average than its k nearest positives are. The discordance rate D is the share of discordant positives. When the neighbors come from positive and negative candidate sets of equal size, D has the chance level 1/2 for features without information about the label. With unequal candidate sets, all 11 chest encoders have rates above 1/2 (0.732 to 0.927) on the 12 chest findings of MIMIC-CXR and CheXpert. These rates increase as the finding becomes rarer. With equal sets, the same encoders have rates below 1/2 (0.277 to 0.463). On the chest test split, linear heads miss 0.301 of the discordant positives and 0.165 of the other positives. Across 22 encoders, 605,443 images, and 8 tasks in 7 domains, the best encoder of every task has a rate below 1/2. Because computing D takes one forward pass per image, a hospital can compare candidate encoders before it trains any head.
