---
title: "Uncertainty Propagation for Echocardiography Clinical Metric Estimation via Contour Sampling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2502.12713"
tags: ["超声心动图", "轮廓采样", "不确定性传播"]
---

# Uncertainty Propagation for Echocardiography Clinical Metric Estimation via Contour Sampling

提出基于轮廓而非分割的不确定性估计方法，可直接从轮廓采样将像素不确定性传播到心功能临床指标，覆盖1264例患者。

[阅读原文](https://arxiv.org/abs/2502.12713)

## 内容

arXiv:2502.12713v2 Announce Type: replace
Abstract: Echocardiography plays a fundamental role in the extraction of clinical parameters (e.g. left ventricular volume and ejection fraction) required to determine the presence and severity of heart-related conditions. When deploying automated techniques for computing these parameters, uncertainty estimation is highly valuable for assessing their utility. Since clinical parameters are usually derived from segmentation maps, there is no clear path for converting pixel-wise uncertainty values into uncertainty estimates in the downstream clinical metric calculation. In this work, we propose a novel uncertainty estimation method based on contouring rather than segmentation. Our method explicitly predicts contour location uncertainty from which contour samples can be drawn. Finally, the sampled contours can be used to propagate uncertainty to clinical metrics. Our proposed method not only provides accurate uncertainty estimations for the task of contouring but also for the downstream clinical metrics on one public and two private cardiac ultrasound datasets containing a total of 1264 patients. Code is available at: https://github.com/ThierryJudge/contouring-uncertainty.
