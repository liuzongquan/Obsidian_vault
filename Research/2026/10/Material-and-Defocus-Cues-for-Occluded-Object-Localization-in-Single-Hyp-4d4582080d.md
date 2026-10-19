---
title: "Material and Defocus Cues for Occluded Object Localization in Single Hyperspectral Images: An Exploratory Study"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23733"
tags: ["高光谱成像", "遮挡定位", "材料分组"]
---

# Material and Defocus Cues for Occluded Object Localization in Single Hyperspectral Images: An Exploratory Study

探索性研究结合NMF材料分组、光学模糊线索与图拉普拉斯传播，在单张高光谱图像中定位被遮挡物体。

[阅读原文](https://arxiv.org/abs/2610.23733)

## 内容

arXiv:2610.23733v1 Announce Type: new
Abstract: Partial occlusion makes object detection difficult when visible regions have weak texture or similar appearance. Hyperspectral imaging provides material-dependent spectra and wavelength-dependent optical blur, which offer complementary evidence for separating objects. We investigate a pipeline that combines nonnegative-matrix-factorization-based material grouping, divergence-based optical cues, and graph Laplacian propagation. The propagated scores support region extraction and bounding-box localization without requiring a separate depth sensor at inference. A collection of 30 indoor and six outdoor hyperspectral scenes acquired using two camera systems provides qualitative examples spanning different materials, depth arrangements, and partial occlusions. The examples illustrate how material information can support separation when optical cues are weak, and how optical cues can distinguish some surfaces with similar material properties. Objects sharing both material and depth remain challenging. This exploratory study establishes the sensing rationale and mathematical formulation, while identifying the quantitative evaluation and implementation details needed to assess detection performance systematically.
