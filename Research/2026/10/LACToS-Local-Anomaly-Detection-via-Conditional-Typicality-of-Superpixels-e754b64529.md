---
title: "LACToS: Local Anomaly Detection via Conditional Typicality of Superpixels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31538"
tags: ["LACToS", "局部异常检测", "超像素"]
---

# LACToS: Local Anomaly Detection via Conditional Typicality of Superpixels

提出基于超像素与条件典型性的局部OOD检测方法LACToS，在医学影像、人脸和X光安检三场景中更稳健。

[阅读原文](https://arxiv.org/abs/2610.31538)

## 内容

arXiv:2610.31538v1 Announce Type: new
Abstract: Local anomaly detection is the task of identifying spatially confined anomalous or out-of-distribution (OOD) regions within an otherwise in-distribution (ID) image. Most existing methods are designed for a specific context, with a strong focus on industrial defect detection, where they achieve excellent performance on well-established benchmarks. However, we observe that these methods can exhibit significant performance drops in other contexts, especially when the inlier distribution is multimodal. To account for this inlier complexity, we propose LACToS, a principled local OOD detection method based on statistical typicality and made tractable through two innovations: (i) grouping pixels into superpixels and (ii) using a computationally efficient proxy to estimate typicality. We evaluate LACToS across three diverse applications spanning medical imaging, human faces, and X-ray security screening. LACToS performs more robustly than prior methods across these benchmarks. The code is released here: https://github.com/voilalab/LACToS.
