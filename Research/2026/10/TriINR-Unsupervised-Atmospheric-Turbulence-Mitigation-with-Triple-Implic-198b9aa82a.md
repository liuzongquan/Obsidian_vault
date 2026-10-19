---
title: "TriINR: Unsupervised Atmospheric Turbulence Mitigation with Triple Implicit Neural Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23454"
tags: ["TriINR", "大气湍流", "隐式表示"]
---

# TriINR: Unsupervised Atmospheric Turbulence Mitigation with Triple Implicit Neural Representations

提出TriINR，将清晰图像、倾斜与模糊分别建模为隐式神经表示，实现与帧数无关的去湍流优化。

[阅读原文](https://arxiv.org/abs/2610.23454)

## 内容

arXiv:2610.23454v1 Announce Type: new
Abstract: Atmospheric turbulence degrades image quality in long-range imaging. The degradation is generally modeled with two spatio-temporally varying components, tilt and blur. Recent unsupervised turbulence mitigation methods have demonstrated the effectiveness of representing a sharp image as an implicit neural representation (INR). However, their tilt and blur representations remain frame-dependent, and the number of optimization parameters grows with the number of input frames. To address this limitation, we propose TriINR, an unsupervised turbulence mitigation method that recovers a sharp image from multiple degraded frames. TriINR represents the sharp image, tilt, and blur as three implicit neural representations. By modeling tilt and blur as spatio-temporal INRs, TriINR achieves frame-count-independent degradation representation and memory-efficient optimization. We further incorporate physical and statistical properties of atmospheric turbulence as constraints on the INRs to improve restoration accuracy. Experiments on synthesized turbulence data with three degradation strengths show that TriINR restores images more robustly across varying turbulence strengths than prior TM methods and achieves the highest accuracy among the evaluated unsupervised methods. Our method also demonstrates robustness on real long-range scenes containing additional non-ideal motion.
