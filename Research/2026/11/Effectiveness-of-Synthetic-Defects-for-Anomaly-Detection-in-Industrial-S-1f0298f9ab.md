---
title: "Effectiveness of Synthetic Defects for Anomaly Detection in Industrial Small Load Carriers"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26868"
tags: ["合成缺陷", "工业异常检测", "Perlin噪声"]
---

# Effectiveness of Synthetic Defects for Anomaly Detection in Industrial Small Load Carriers

评估合成缺陷训练在真实小载具数据上的效果，无监督方法AUROC达0.87-0.90，基准结论难迁移。

[阅读原文](https://arxiv.org/abs/2611.26868)

## 内容

arXiv:2611.26868v1 Announce Type: new
Abstract: Recent industrial anomaly detection methods use procedural noise to generate synthetic training defects. Their effectiveness in real-world settings and the impact of different noise generation methods have not been sufficiently investigated. We evaluate the effectiveness of training using synthetic defects for both supervised and unsupervised methods, the impact of different noise generation methods, and the differences in detection performance between benchmark datasets and a real-world small load carrier (SLC) dataset. Trained on synthetic defects only, a supervised classifier reaches 0.65 AUROC on real SLC defects, while three unsupervised methods using the same kind of noise (Perlin) reach 0.87--0.90. Except for SuperSimpleNet, which fails with the foreground-confined fractal Brownian motion (fBm) recipe, models trained with the custom recipe or with nine other noise types do not differ reliably from those trained with Perlin noise. Finally, results with synthetic defects on benchmark datasets do not carry over to the SLC dataset, possibly because the synthetic defects differ too much from the real ones (a larger angle in feature space). These results call for caution when training models on synthetic defect images.
