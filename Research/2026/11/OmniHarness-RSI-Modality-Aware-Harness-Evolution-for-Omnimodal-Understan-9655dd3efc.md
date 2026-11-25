---
title: "OmniHarness-RSI: Modality-Aware Harness Evolution for Omnimodal Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32951"
tags: ["OmniHarness", "全模态理解", "Agent工作流"]
---

# OmniHarness-RSI: Modality-Aware Harness Evolution for Omnimodal Understanding

提出OmniHarness-RSI按模态分解演化Agent工作流，提升全模态视频理解基准准确率。

[阅读原文](https://arxiv.org/abs/2611.32951)

## 内容

arXiv:2611.32951v1 Announce Type: new
Abstract: Recent advances in harness-based recursive self-improvement (RSI) have improved video understanding by evolving executable agent workflows without updating foundation model parameters. However, extending this paradigm to omnimodal understanding remains challenging, as the heterogeneous and interdependent nature of multimodal perception and reasoning creates a complex evolution space, making targeted harness optimization difficult. To address these challenges, we propose OmniHarness-RSI, a modality-aware framework for evolving agent harnesses. Specifically, we factorize the evolution space into three capability dimensions: modality routing and collaboration, modality-aware evidence localization, and modality-specific perception. Based on this factorization, we construct a Factorized-Harness Agent integrating specialized perception experts and audio-video retrieval tools. We further introduce modality-guided harness evolution, which identifies deficiencies through structured modality-capability attribution and refines corresponding harness strategies through interactive code revisions and execution feedback. Validation-guided selection and held-out evaluation assess generalization within and across datasets. Experiments on WorldSense, Daily-Omni, and OmniVideoBench demonstrate test accuracy improvements of 8.86, 8.13, and 6.23 percentage points, respectively, consistently outperforming modality-agnostic RSI. The evolved harnesses also demonstrate cross-dataset transfer without adaptation, while reducing planner calls and viewed frames.
