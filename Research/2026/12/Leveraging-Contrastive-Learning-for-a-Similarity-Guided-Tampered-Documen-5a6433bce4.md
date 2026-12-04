---
title: "Leveraging Contrastive Learning for a Similarity-Guided Tampered Document Data Generation Pipeline"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.17322"
tags: ["篡改文档生成", "对比学习", "数据合成"]
---

# Leveraging Contrastive Learning for a Similarity-Guided Tampered Document Data Generation Pipeline

针对篡改文档合成中的视觉不匹配与裁剪不当两类失败模式，引入裁剪相似度网络与框质量评估网络，七种模型同协议训练下像素级F1平均相对提升23.1%。

[阅读原文](https://arxiv.org/abs/2602.17322)

## 内容

arXiv:2602.17322v2 Announce Type: replace
Abstract: Detecting tampered text in document images is a challenging task due to data scarcity, which has led previous work to propose rule-based pipelines for generating tampered documents. In this work, we identify two recurring failure modes in these pipelines: visual mismatches between source and target regions, and poorly defined crops that cut through characters or include neighboring content. Both leave highly visible artifacts that are rarely observed in real-world manipulations, undermining the ability of detectors trained on such data to learn robust, generalizable features. To address these failure modes, we introduce a crop-similarity network that compares source and target regions and a bounding-box quality assessment network that evaluates whether a crop tightly encloses the intended characters. We train the crop-similarity network using contrastive learning with a novel strategy for mining visually consistent positives. Our similarity-guided generation framework leverages both networks to produce high-quality tampered document images. To isolate the effect of the generation strategy, we train seven models under identical protocols on datasets generated from the same source images using our method and existing approaches. Across architectures and open-source datasets, our framework yields consistent performance improvements, with an average relative pixel-level F1 gain of 23.1\%.
