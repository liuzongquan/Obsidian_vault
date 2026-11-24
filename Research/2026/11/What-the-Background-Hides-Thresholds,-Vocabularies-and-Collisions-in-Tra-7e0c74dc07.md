---
title: "What the Background Hides: Thresholds, Vocabularies and Collisions in Training-Free Open-Vocabulary Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28966"
tags: ["开放词表分割", "背景阈值", "评测审计"]
---

# What the Background Hides: Thresholds, Vocabularies and Collisions in Training-Free Open-Vocabulary Segmentation

审计13种免训练开放词表分割方法的背景处理配置，发现统一协议下PASCAL VOC差距达22.8 mIoU并改变方法排序。

[阅读原文](https://arxiv.org/abs/2611.28966)

## 内容

arXiv:2611.28966v1 Announce Type: new
Abstract: Training-free open-vocabulary semantic segmentation (OVSS) built on CLIP has advanced rapidly, with methods typically ranked by mean intersection-over-union (mIoU) across standard benchmarks. On datasets with a background class, however, implementations rely on per-dataset thresholds and background word lists that are rarely documented or unified (11 of 13 surveyed methods configure per-dataset background decisions). We audit configurations and papers of 13 training-free OVSS methods, re-run seven from official codebases, and compare official settings against a strict unified protocol under pre-registered contracts. The protocol gap depends strongly on the benchmark---ranging from 22.8 mIoU points on PASCAL VOC (VOC21) to 0.1 points (indistinguishable from zero) on ADE20K---and alters pairwise method rankings. Despite large shifts in absolute mIoU, most of the reported improvement of later CLIP-only methods over SCLIP remains under the unified protocol (roughly 79% of the published gain). Decomposing official background handling shows that it combines numeric settings and class-name files whose dominant component reverses across benchmarks, while no tested tuning-free rule transfers reliably across all datasets. Moreover, exact collisions between background words and target names---present in six of seven official COCO-Object configurations through "bed"---make affected classes unpredictable under official post-processing, while the main per-class drops under language-model-generated vocabularies on VOC21 are largely attributable to a few generated terms. We offer reporting recommendations and release our evaluation code, frozen configurations, contracts, and a collision-check tool.
