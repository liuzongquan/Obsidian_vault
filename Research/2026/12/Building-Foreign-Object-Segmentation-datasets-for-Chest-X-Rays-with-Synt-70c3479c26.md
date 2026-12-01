---
title: "Building Foreign Object Segmentation datasets for Chest X-Rays with Synthetic-trained proposals"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2501.12022"
tags: ["CheXtra", "异物分割", "合成数据"]
---

# Building Foreign Object Segmentation datasets for Chest X-Rays with Synthetic-trained proposals

用合成渲染异物训练类无关候选生成器，在两组真实胸片数据集上均达0.50与0.58平均召回。

[阅读原文](https://arxiv.org/abs/2501.12022)

## 内容

arXiv:2501.12022v2 Announce Type: replace
Abstract: Foreign objects and support devices such as catheters, lines, retained surgical items, and ingested objects are among the most common abnormal findings on chest radiographs, and their misplacement is frequent and time-critical. Support lines are malpositioned in 3-14% of cases. Pixel-level masks for these objects barely exist, and every cheap label-free route (i.e. foundation segmenters, unsupervised discovery, ...) breaks on thin, rare, or unmentioned devices. We train CheXtra, a class-agnostic object-proposal generator that locates foreign-object regions for a human to verify and refine. We composite procedurally rendered foreign objects onto real, device-free radiographs, which yields exact masks for diverse appearances. Against thirteen off-the-shelf, unsupervised, and cross-domain proposers on two unseen real chest-X-ray datasets, CheXtra is the only label-free method working on both domains, at Average Recall 0.50 and 0.58. The strongest baseline reaches 0.72 on one domain and falls to 0.05 on the other. At the few-proposal budget a curator uses, CheXtra recalls thin catheters at 0.44, against 0.01 or below for every off-the-shelf method. Ablations identify device-appearance diversity as the dominant transfer factor, with no consistent benefit from anatomical placement realism and limited impact of corpus scaling. A human-in-the-loop engine, Chevron, allows reassembling of fragmentations into masks and class-assignment of proposals by clustering, retrieval and manual curation. We release the code for synthetic data generation at https://github.com/ConstantinSeibold/CXR\_SynthFB and Chevron at https://github.com/ConstantinSeibold/chevron-data-curator
