---
title: "GroundedVDR: Grounding Video-to-Web Evidence Dependencies in Video Deep Research"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25493"
tags: ["GroundedVDR", "视频深度研究", "证据接地"]
---

# GroundedVDR: Grounding Video-to-Web Evidence Dependencies in Video Deep Research

提出证据接地基准GroundedVDR，分项评测视频定位与网页证据定位，发现最佳系统问答准确率76%但几乎无完整网页证据。

[阅读原文](https://arxiv.org/abs/2610.25493)

## 内容

arXiv:2610.25493v1 Announce Type: new
Abstract: Video large multimodal models have improved at identifying cross-frame visual evidence and conducting open-web retrieval, as reflected in recent video deep research (VDR) benchmarks. However, existing VDR benchmarks primarily evaluate tool-use trajectories and final responses without verifying whether a model actually uses the temporal video information or the retrieved web evidence. To fill this gap, we introduce \method{}, an evidence-grounded benchmark with three features. First, it combines human review with restricted-access probing across multiple models to exclude questions answerable from parametric knowledge or a single information source. Second, each question carries structured video-to-web evidence annotations that link the relevant video segments to their supporting web evidence. Third, its evaluation protocol separately scores video grounding, web evidence grounding, and final-answer correctness. Across eight multimodal agent systems, the best reaches 76.0\% answer accuracy, yet none recovers the complete required web evidence for more than 8\% of questions. Our benchmark is publicly available at \url{https://huggingface.co/datasets/hh721/vdr\_temp}.
