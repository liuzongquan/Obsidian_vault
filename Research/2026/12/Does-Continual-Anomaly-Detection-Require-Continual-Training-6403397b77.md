---
title: "Does Continual Anomaly Detection Require Continual Training?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.01856"
tags: ["持续异常检测", "GCR", "检测器路由"]
---

# Does Continual Anomaly Detection Require Continual Training?

比较六类检测器发现保留并路由各类别检测器即可跨类别巡检，30类混合池10900张图路由全部正确，无需重训旧模型。

[阅读原文](https://arxiv.org/abs/2601.01856)

## 内容

arXiv:2601.01856v4 Announce Type: replace
Abstract: Continual anomaly detection learns the normal appearance of new products while continuing to inspect earlier ones. This setting arises when product categories arrive over time and historical training images are no longer available. Existing methods often update a shared detector and constrain these updates or replay historical information to reduce forgetting. We ask whether adding a new category requires updating detectors already built for earlier categories. To answer this question, we compare six detector families on MVTec AD and VisA using baselines that build each category's detector once, keep it fixed, and select it for an unlabeled test image. Geometry-Consistent Routing (GCR) makes this selection by comparing test patches with each category's normal references. These comparisons distinguish detection lost through routing from changes due to learning, and initial gains from those retained after later tasks. Preserving and routing detectors extends inspection across both datasets without retraining earlier detectors; routing also remains correct for all 10,900 images in a mixed industrial and medical pool of 30 categories. Further learning helps in some settings and, with real historical images, can replace separate detectors with a stronger shared model. However, initial gains can disappear during later tasks, while low forgetting can accompany weak detection throughout. Adding categories and benefiting from further detector updates are therefore separate questions.
