---
title: "Data Scaling Laws in Stereo Matching: From In-domain Fitting to Cross-domain Generalization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38600"
tags: ["XStereo", "立体匹配", "数据缩放律"]
---

# Data Scaling Laws in Stereo Matching: From In-domain Fitting to Cross-domain Generalization

构建含20万样本的XStereo数据集研究立体匹配数据缩放律，发现域内呈两段式规律而跨域更依赖覆盖多样性。

[阅读原文](https://arxiv.org/abs/2610.38600)

## 内容

arXiv:2610.38600v1 Announce Type: new
Abstract: In the era of large models, stereo matching is developing towards generalizable foundation models trained on million-scale synthetic images. However, how model performance scales up with synthetic data is still underexplored. In this work, we preliminarily investigate the in-domain and cross-domain data scaling laws in stereo matching. A realistic synthetic dataset, named XStereo, containing 200 thousand samples is first built to serve as a high-quality benchmark for data scaling research. In-domain training on five large-scale datasets demonstrate a two-regime scaling behavior with data, transitioning from the standard power law to saturation, where the critical transition point is approximately invariant under a fixed model. Cross-domain performance exhibits a substantially weaker and less predictable dependence on the source-domain data scale. The distribution and coverage diversity are more effective for diminishing domain gaps. More instructive suggestions are provided for high-efficiency data construction and training. The insightful findings are significant verification and extension of the existing scaling laws in both language and vision, paving the way to efficient and stronger stereo matching. The XStereo dataset is public at https://huggingface.co/datasets/Tong-Zhao/XStereo.
