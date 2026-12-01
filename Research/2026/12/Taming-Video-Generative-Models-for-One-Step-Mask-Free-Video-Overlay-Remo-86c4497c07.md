---
title: "Taming Video Generative Models for One-Step Mask-Free Video Overlay Removal"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38788"
tags: ["SmartEraser", "视频去水印", "单步生成"]
---

# Taming Video Generative Models for One-Step Mask-Free Video Overlay Removal

把视频生成模型改造成单步免掩码叠加物去除，并用特权掩码课程逐步撤除训练期掩码，附1,000条合成视频基准。

[阅读原文](https://arxiv.org/abs/2611.38788)

## 内容

arXiv:2611.38788v1 Announce Type: new
Abstract: Video overlay removal aims to recover clean footage obscured by overlays such as subtitles, watermarks, and logos. Existing methods often require multiple inference steps and input masks. We present SmartEraser, which adapts a video generative model for one-step mask-free overlay removal. Because overlays typically leave much of the original scene visible, SmartEraser starts restoration directly from the overlaid video. We formulate restoration as residual regression in the model's representation space using Overlay-to-Clean Residual Matching (OCRM). The model learns restoration corrections from stochastic interpolants between the representations of paired overlaid and clean videos. At inference, the model restores the overlaid video in a single step. Synthetic training pairs provide ground-truth masks, but accurate masks are difficult to obtain at test time. During training, we apply the Privileged Mask Curriculum (PMC) learning strategy, which initially uses these masks as spatial guidance and gradually reduces their availability. As mask guidance is withdrawn, the model learns to restore videos without input masks. We also introduce SmartEraser-Bench, which contains 1,000 synthetic videos simulating real-world overlay scenarios across ten categories and 100 real-world videos collected online. Extensive experiments demonstrate that our approach outperforms existing methods in both visual quality and temporal consistency.
