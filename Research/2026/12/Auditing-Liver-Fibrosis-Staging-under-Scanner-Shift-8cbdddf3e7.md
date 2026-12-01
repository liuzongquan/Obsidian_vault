---
title: "Auditing Liver Fibrosis Staging under Scanner Shift"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38046"
tags: ["肝纤维化", "扫描仪偏移", "评估协议"]
---

# Auditing Liver Fibrosis Staging under Scanner Shift

在三台扫描仪460例MRI审计肝纤维化分期，发现合并交叉验证掩盖裁剪失败，留一扫描仪评估下无方案超越深度流。

[阅读原文](https://arxiv.org/abs/2611.38046)

## 内容

arXiv:2611.38046v1 Announce Type: new
Abstract: Pooled cross validation, in which every scanner appears in every training fold, is a common way to evaluate liver fibrosis staging models. When case mix differs between scanners, it can reward a model for recognizing the scanner rather than the liver. We audit a staging pipeline with a deep and a radiomic stream on 460 MRI examinations from three scanners, comparing protocols that differ only in which scanners contribute labeled training data; the primary endpoint, a within scanner C index, was fixed in advance. Pooled cross validation concealed an extraction error that emptied the liver crop in a quarter of the examinations. We found it by tracing why the forest's cirrhosis AUC on scanner B2 was 0.726 under pooled folds but 0.171 with B2 held out. Under leave one scanner out evaluation, where one scanner had guided earlier development, no declared alternative, including three planned interventions, beat the deep stream (C index 0.646), and the radiomic forest, which was indistinguishable from it in distribution, was significantly worse. Every representation we tested encoded the scanner, and label free harmonization neither removed this signal nor lifted the radiomic stream clearly above the deep stream. A histopathology replication with three frozen foundation models showed inflated accuracy under splits that share patients (slight for the two pathology specific encoders), near perfect hospital identification, and no transfer benefit from harmonization. Here, the choice of evaluation protocol changed which pipeline looked best. Code: https://github.com/Purdue-M2/auditing-liver-fibrosis-staging
