---
title: "Evidence-Driven Failure Diagnosis and Recovery for Video Object Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38601"
tags: ["VIGIL", "视频分割", "SAM 3"]
---

# Evidence-Driven Failure Diagnosis and Recovery for Video Object Segmentation

提出证据驱动自纠正框架，VLM联合判断正确性与定位，四个视频分割基准提升且比Dual-Agent快3.3倍。

[阅读原文](https://arxiv.org/abs/2611.38601)

## 内容

arXiv:2611.38601v1 Announce Type: new
Abstract: Despite advances in visual object tracking, occlusions, appearance changes, and distractors continue to cause persistent failures. Existing methods improve propagation robustness, while recent VLM-based approaches enable explicit verification and correction. However, reliable self-correction requires more than detecting errors and predicting corrections: it demands principled decisions about when to intervene, whether a correction is reliable, and when additional evidence is necessary. We address these challenges with an evidence-driven self-correcting framework comprising three components: (i) a training-free sequential failure detector that accumulates evidence from temporal dynamics, (ii) a unified VLM that jointly assesses tracking correctness and localization, trained with identity-conditioned contrasts for recovery and restraint, and (iii) active zooming with confidence-aware commitment to resolve identity ambiguity and prevent unreliable memory updates. Our framework improves SAM~3 on all four VOS benchmarks while running 3.3$\times$ faster than Dual-Agent, detects 86\% of failures on SA-V with nearly half of Dual-Agent's inspections, and transfers to SAM~2.1 and SeC without adaptation, gaining up to 15.4 J&F. Project page: https://valaybundele.github.io/VIGIL.
