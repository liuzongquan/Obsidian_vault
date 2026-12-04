---
title: "CADE: Continual Weakly-supervised Video Anomaly Detection with Ensembles"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.06840"
tags: ["CADE", "持续学习", "弱监督视频异常检测"]
---

# CADE: Continual Weakly-supervised Video Anomaly Detection with Ensembles

提出首个结合持续学习与弱监督视频异常检测的框架CADE，用双生成器处理不平衡与标签不确定，并用多判别器集成缓解遗忘，在ShanghaiTech等数据集上显著优于现有方法。

[阅读原文](https://arxiv.org/abs/2512.06840)

## 内容

arXiv:2512.06840v2 Announce Type: replace
Abstract: Video anomaly detection (VAD) has long been studied as a crucial problem in public security and crime prevention. In recent years, weakly-supervised VAD (WVAD) have attracted considerable attention due to their easy annotation process and promising research results. While existing WVAD methods tackle mainly on static datasets, the possibility that the domain of data can vary has been neglected. To adapt such domain-shift, the continual learning (CL) perspective is required because otherwise additional training only with new coming data could easily cause performance degradation for previous data, i.e., forgetting. Therefore, we propose a brand-new approach, called Continual Anomaly Detection with Ensembles (CADE) that is the first work combining CL and WVAD viewpoints. Specifically, CADE uses the Dual-Generator(DG) to address data imbalance and label uncertainty in WVAD. We also found that forgetting exacerbates the "incompleteness'' where the model becomes biased towards certain anomaly modes, leading to missed detections of various anomalies. To address this, we propose to ensemble Multi-Discriminator (MD) that capture missed anomalies in past scenes due to forgetting, using multiple models. Extensive experiments show that CADE significantly outperforms existing VAD methods on the common multi-scene VAD datasets, such as ShanghaiTech and Charlotte Anomaly datasets.
