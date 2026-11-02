---
title: "STAR-FER: Adaptive Selective Restoration for Edge-Based Low-Resolution Facial Expression Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41310"
tags: ["STAR-FER", "低分辨率", "表情识别"]
---

# STAR-FER: Adaptive Selective Restoration for Edge-Based Low-Resolution Facial Expression Recognition

提出尺度与任务自适应的选择性修复框架，在x2-x8退化下平均准确率80.92%，比SR-FER省54.29%算力。

[阅读原文](https://arxiv.org/abs/2610.41310)

## 内容

arXiv:2610.41310v1 Announce Type: new
Abstract: Variable interaction distances continuously degrade facial resolution in edge-based affective interaction, making low-resolution facial expression recognition (FER) difficult under limited computation. Full-face image or feature restoration incurs substantial overhead, whereas lightweight recognition pipelines may miss local cues that remain discriminative after degradation. We propose STAR-FER, a scale-and-task-adaptive selective restoration framework that balances recognition performance and resource constraints. A lightweight image-scale conditioned Gate jointly predicts a pixel-wise spatial ranking and a continuous restoration budget, then applies exact-support projection to obtain an input-dependent free-form mask. The mask-conditioned restorer retains complete facial context while concentrating sparse restoration and residual insertion on the selected support. Across seven degradation scales from x2 to x8 on the complete RAF-DB test set, STAR-FER achieves 80.92% mean accuracy and 71.64% Macro-F1, improving the low-resolution ResNet-18 baseline by 2.25 and 2.71 percentage points, respectively. It surpasses SR-FER by 1.04 accuracy points while requiring 8.84 GFLOPs, a 54.29% reduction, with 28.01% mean mask coverage, and maintains effective recognition at unseen non-integer scales. These results show that spatial-ranking and continuous-budget driven selective restoration reduces spatial modification and computation while maintaining low-resolution FER performance, offering an efficient path to resource-constrained affective interaction.
