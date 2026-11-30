---
title: "A Tailored V&V Framework for Robust, Certified AI in Autonomous Asteroid Landing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37271"
tags: ["着陆点选择", "AI认证", "V&V"]
---

# A Tailored V&V Framework for Robust, Certified AI in Autonomous Asteroid Landing

为小行星着陆安全选址流程加入AI危险检测与像素级故障分割模块，并提出定制化验证与认证方法。

[阅读原文](https://arxiv.org/abs/2611.37271)

## 内容

arXiv:2611.37271v1 Announce Type: cross
Abstract: Vision-based navigation (VBN) has become the standard solution for autonomous planetary landing across recent exploration missions. Within these missions, the Safe Landing Site Selection (SLSS) functionality is critical to mission success and demands particular reliability, especially in presence of AI-based components. In fact, these components offer increased performance but demand tailored certification procedures. In this work, we augment an SLSS pipeline by integrating AI-based Hazard Detection alongside conventional range, illumination and slope information to enhance its performance in presence of straylight image artifacts. We propose a dedicated pre-processing module for pixel-level fault segmentation to actively mask these artifacts, ensuring they are excluded from the landing site selection logic and demonstrating improved performance of the full pipeline. For this module, we present a tailored Verification \& Validation (V\&V) approach leveraging state-of-the-art methods to enhance the data representativeness, model robustness to adversarial and space-specific perturbations and certification of error bounds. The methods proposed in our framework are evaluated individually and integrated into the whole SLSS loop to prove performance enhancement on the SLSS task. The pre-processing module and the related V\&V approach are designed to be reusable in other VBN pipelines and establish a promising pathway for certifying complex, deep-learning-based navigation strategies for future interplanetary exploration.
