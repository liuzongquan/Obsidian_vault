---
title: "Perceptual Weight Space Programming for Diffusion Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18690"
tags: ["权重编辑", "扩散超分", "GPT-6 Astra"]
---

# Perceptual Weight Space Programming for Diffusion Super-Resolution

让大模型在受限条件下编辑U-Net少量权重以提升扩散超分感知质量，并指出反馈分数上升可能掩盖真实退化。

[阅读原文](https://arxiv.org/abs/2611.18690)

## 内容

arXiv:2611.18690v1 Announce Type: new
Abstract: Diffusion models for image super-resolution can recover scene content while producing distracting artifacts or unbalanced colors. We study whether a large language model (LLM) can improve perceptual quality by editing a small subset of existing U-Net weights without a clean reference image. The proposed framework provides the editor with architecture code, selected weights, activation summaries, and sampling previews. It permits up to 1,020 candidate trials while limiting accepted changes to three layers and fewer than 0.1\% of model parameters. The evaluation protocol uses ResShift, SinSR, and SUPIR and compares GPT-6 Astra with a specified Qwen3-VL model under matched access. Feedback metrics guide editing, while separate quality metrics and blinded human comparisons evaluate the final weights. We also report an executed color calibration experiment using real photographs and two small residual networks. This experiment demonstrates correction of a fixed color shift and reveals that an improving feedback score can accompany worse performance on unseen scenes. A separate lightweight super-resolution experiment isolates modest changes in luminance detail while preserving color. The findings motivate restricted updates and independent evaluation of perceptual weight editing.
