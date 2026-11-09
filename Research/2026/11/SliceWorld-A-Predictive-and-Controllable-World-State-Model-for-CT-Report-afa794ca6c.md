---
title: "SliceWorld: A Predictive and Controllable World-State Model for CT Report Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.24371"
tags: ["SliceWorld", "CT报告", "世界状态模型"]
---

# SliceWorld: A Predictive and Controllable World-State Model for CT Report Generation

SliceWorld把轴位CT序列建模为世界状态演进，用因子化隐状态生成报告并支持病灶因子干预。

[阅读原文](https://arxiv.org/abs/2605.24371)

## 内容

arXiv:2605.24371v2 Announce Type: replace-cross
Abstract: CT report generation (CTRG) requires models to summarize three-dimensional anatomical context and pathological findings from hundreds of axial slices. Existing methods typically learn a direct image-to-text mapping, providing limited mechanisms for modeling how CT evidence evolves across slices or how reports respond to controlled changes in latent lesion-related factors. We propose SliceWorld, a CT-specific world-state framework that treats an axial CT scan as an ordered sequence along the z-axis. SliceWorld encodes prefix CT evidence into factor-aware latent states containing anatomy, lesion, and uncertainty components, and projects these states into world tokens used for multi-step future-slice feature prediction, lesion-factor intervention, and LLM-based report generation. The model is first pretrained on CT slice sequences with predictive, factor-aware, and counterfactual objectives, and is then fine-tuned on paired CT-report data. Experiments on M3D-Cap and CT-RATE show that SliceWorld improves natural language generation metrics and clinically oriented automatic evaluation. Further analyses demonstrate multi-horizon future-slice prediction, measurable factor alignment, reduced-slice robustness, and selective lesion-sensitive report modulation. Code is available at https://github.com/synlp/SliceWorld.
