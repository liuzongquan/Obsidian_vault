---
title: "When Visual Adaptation Erodes Text Anchors: Cross-Model Anchor Sharing for Zero-Shot Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05319"
tags: ["CoMAS", "零样本异常检测", "锚点共享"]
---

# When Visual Adaptation Erodes Text Anchors: Cross-Model Anchor Sharing for Zero-Shot Anomaly Detection

提出跨模型锚点共享框架CoMAS，缓解视觉适配中的文本锚侵蚀，提升零样本异常检测。

[阅读原文](https://arxiv.org/abs/2612.05319)

## 内容

arXiv:2612.05319v1 Announce Type: new
Abstract: Zero-shot anomaly detection (ZSAD) aims to detect anomalies in unseen categories without target-domain training. CLIP-based methods learn normal and abnormal text anchors, while recent approaches also adapt visual features. We find that visual adaptation changes how these anchors evolve: they continue to move, but their separation barely grows, unlike in prompt-only learning. We call this phenomenon anchor erosion. We propose CoMAS, a Cross-Model Anchor Sharing framework in which two complementary decoders share one pair of text anchors. In Shared-Anchor Co-Reading, a lightweight structural decoder on frozen DINO features reads the same anchors as the adapted CLIP decoder, so that both decoders score patches against a common normal-abnormal reference and both pixel-level losses train the anchors, which keep separating despite visual adaptation. On the CLIP branch, a DINO-Guided Adapter injects structural context into the adapted features, while Cross-Model Residual Generation corrects their normal bias through a bounded, patch-specific visual residual. The two maps are fused into the final anomaly map. Across 15 industrial and medical datasets, CoMAS achieves the best image-level AUROC on all nine detection benchmarks and the best PRO on 11 of 12 localization benchmarks among the compared CLIP-based methods. Controlled comparisons with the same encoders show that shared-anchor learning improves cross-domain transfer beyond simply adding a second encoder or increasing anchor separation. The code will be available at https://github.com/wenyang001/CoMAS.
