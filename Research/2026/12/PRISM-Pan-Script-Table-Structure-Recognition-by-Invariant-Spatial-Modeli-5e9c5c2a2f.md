---
title: "PRISM: Pan-Script Table Structure Recognition by Invariant Spatial Modeling"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39900"
tags: ["PRISM", "表格结构识别", "多语言"]
---

# PRISM: Pan-Script Table Structure Recognition by Invariant Spatial Modeling

提出PRISM多语言表格结构识别管线与SPECTRUM模型，发布两个非拉丁语系基准，TSR提升4.9个百分点。

[阅读原文](https://arxiv.org/abs/2611.39900)

## 内容

arXiv:2611.39900v1 Announce Type: cross
Abstract: Table Structure Recognition (TSR) is a fundamental task in document intelligence, underpinning downstream applications such as Table Reconstruction (TR) and Complex Table Reasoning (CTR). Existing TSR methods are largely English-centric and often rely on script-specific textual cues, limiting their generalization to non-Latin languages. We present PRISM, a decoupled multilingual TSR pipeline that integrates physical and logical structures to generate faithful table reconstructions, enabling robust multilingual TR and CTR. At its core, PRISM employs SPECTRUM, a script-agnostic Physical TSR model. SPECTRUM learns geometry-centric representations through masking-based augmentation and substantially improves cross-script generalization without requiring multilingual supervision. We demonstrate that the improved TSR achieved by PRISM consistently translates to downstream gains in both TR and CTR. To facilitate comprehensive evaluation, we introduce two first-of-their-kind multilingual benchmarks: CUSTARD (1,215 TSR-annotated tables in 12 non-Latin languages) and TRIFLE (364 diverse non-Latin tables for TR and CTR). Extensive experiments show that PRISM improves multilingual TSR by 4.9 p.p., yielding downstream gains of 3.5 p.p. in TR and 2.8 p.p. in CTR while maintaining competitive performance on standard English benchmarks. We release our code, models, and benchmark at https://github.com/JahanviRajputTIH/PRISM.git.
