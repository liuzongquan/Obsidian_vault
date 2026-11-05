---
title: "PhotoGuider: Composition-Aware Cropping and 360{\\deg} View Framing with Explainable Photographic Assessments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02897"
tags: ["PhotoGuider", "构图裁剪", "360度取景"]
---

# PhotoGuider: Composition-Aware Cropping and 360{\deg} View Framing with Explainable Photographic Assessments

提出先测量后取景的PhotoGuider，用四类构图token与MLLM解释完成360度取景与裁剪。

[阅读原文](https://arxiv.org/abs/2611.02897)

## 内容

arXiv:2611.02897v2 Announce Type: replace
Abstract: Traditional image cropping assumes the photograph already contains the composition worth keeping, and asks only where to crop. A full 360$^{\circ}$ scene offers no such guarantee: the viewing direction in a scene has to be discovered before anything can be framed. We present PhotoGuider, a measure-then-frame method that answers both questions with compact learned scorers over one shared set of composition-aware features. The designed features are extracted using foundation and task-specific vision models and structured into four photographic tokens: Subject, Composition, Aesthetics, and Integrity. Our MLLM explainer is fine-tuned to generate composition-related explanations conditioned on images and measured token assessments. To our knowledge, PhotoGuider is the first method to combine explicit composition-based direction selection in 360$^{\circ}$ panoramas with refined framing, camera-parameter output for native re-rendering, and measurement-conditioned explanations. On two standard 2D cropping benchmarks, PhotoGuider achieves the highest average mIoU performance against ground-truth crops. In a blind ranking study, 120 participants ranked three cropping methods over 100 panoramic scenes from the public Poly Haven HDRI library, placing our framings first in 53.2% of cases, against 27.3% and 19.5% for two strong alternatives. Project page: https://ntuneillee.github.io/research/photoguider/
