---
title: "PixelOne: From Options to Pixels in a Single Forward for GUI Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30235"
tags: ["PixelOne", "GUI定位", "单次前向"]
---

# PixelOne: From Options to Pixels in a Single Forward for GUI Grounding

论文提出 PixelOne，用空间蒸馏把搜索教师能力迁移到原生分辨率单次前向着色的 GUI 点击模型。

[阅读原文](https://arxiv.org/abs/2611.30235)

## 内容

arXiv:2611.30235v2 Announce Type: replace-cross
Abstract: GUI grounding requires precise clicks at low latency. Recent models such as GUI-Decisions and GUI-Swift predict coordinates in one forward pass using fixed global bins with local refinement. However, screenshot downsampling removes detail needed to locate small controls, while fixed bins cover larger pixel ranges at higher resolutions. We introduce PixelOne, which transfers spatial knowledge from a search teacher to a student that predicts clicks directly from screenshots at native resolution. The teacher uses VideoJEV's text-option scorer to select rows and columns and progressively zoom into candidate regions. The student inherits the teacher's parameters and matches its distributions over explored regions through spatial distillation alongside box supervision. At inference, the same decision head selects a visual token, and a lightweight pixel head predicts the click within it, all in one forward pass. A click-aligned loss encourages pixels inside the target box to score above those outside. Across four benchmarks, PixelOne-Pro-35B-A3B achieves 83.8% mean accuracy, the highest among the evaluated single-forward grounders, with a mean latency of 0.43 s per target.
