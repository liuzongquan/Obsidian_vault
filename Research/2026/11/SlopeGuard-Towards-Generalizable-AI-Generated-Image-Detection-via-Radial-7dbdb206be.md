---
title: "SlopeGuard: Towards Generalizable AI-Generated Image Detection via Radial Spectral Slope Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22727"
tags: ["SlopeGuard", "AI图像检测", "径向谱斜率"]
---

# SlopeGuard: Towards Generalizable AI-Generated Image Detection via Radial Spectral Slope Guidance

将径向谱斜率这一紧凑描述子与语义特征结合，AIGCDetectBench与GenImage平均准确率分别达97.5%与97.8%。

[阅读原文](https://arxiv.org/abs/2611.22727)

## 内容

arXiv:2611.22727v1 Announce Type: new
Abstract: AI-generated image detectors often overfit to generator-specific artifacts, hindering generalization to unseen synthesis pipelines. Existing frequency-based methods usually learn high-dimensional spectral patterns that may preserve generator-dependent variations. We explore Radial Spectral Slope, a compact descriptor of global spectral decay that captures transferable spectral trends while suppressing fine-grained variations. Our analysis shows that real and generated images exhibit systematic but generator-dependent slope differences, indicating that slope provides useful forensic evidence but is insufficient as a standalone decision criterion. This motivates combining spectral slope with semantic representations for more robust detection. Based on this insight, we propose SlopeGuard, which couples slope-aware data processing with slope guided feature learning to construct informative patch-based views, integrate Radial Spectral Slope with semantic features, and adapt prior preservation according to spectral atypicality. Extensive experiments demonstrate that SlopeGuard achieves state-of-the-art mean accuracies of 97.5% on AIGCDetectBench, 97.8% on GenImage, and 85.1% on AIGIBench, while maintaining competitive performance under blur, cropping, JPEG compression, and additive noise.
