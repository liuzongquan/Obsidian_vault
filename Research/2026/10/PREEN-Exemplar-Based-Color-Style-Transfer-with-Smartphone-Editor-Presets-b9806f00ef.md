---
title: "PREEN: Exemplar-Based Color Style Transfer with Smartphone Editor Presets"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36896"
tags: ["PREEN", "色彩迁移", "编辑器预设"]
---

# PREEN: Exemplar-Based Color Style Transfer with Smartphone Editor Presets

提出PREEN将色彩迁移回归为29维编辑器预设，用教师伪预设和LoRA训练，保持结构并领先基线。

[阅读原文](https://arxiv.org/abs/2610.36896)

## 内容

arXiv:2610.36896v1 Announce Type: new
Abstract: We present PREEN (Preset Regression via an Exemplar-based Editor Network), which casts color style transfer as regression onto the 29 parameters of a deterministic image editor. Given a content image and a style reference, PREEN predicts a preset, a vector of editor slider values that is interpretable and editor-consumable, not a raster image. The key obstacle is supervision, since an arbitrary real reference lacks a preset ground truth. We therefore supervise with a style-transfer teacher, whose target looks we invert into the editor's parameter space as pseudo-presets, then pretrain a CLIP-conditioned regressor and refine it with LoRA under an image-level CIELAB loss. On the human-curated PST50 benchmark, PREEN applies the reference's color while preserving structural fidelity, leading the baselines on pixel- and perceptual-fidelity metrics. The preset is compact and predicted at sub-second on-device latency. The low-dimensional subspace also exposes a single inference-time strength knob that traces a continuous default-to-vivid trajectory in one forward pass, with every intermediate state a valid editor preset. A two-axis human study shows that raters prefer the vivid end for matching the reference but the default as a standalone photo, a trade-off the knob spans without retraining.
