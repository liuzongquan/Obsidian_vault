---
title: "SCRiD: Spatial and Contextual References for Generalizable AI-Generated Video Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24524"
tags: ["SCRiD", "AI视频检测", "空间上下文参考"]
---

# SCRiD: Spatial and Contextual References for Generalizable AI-Generated Video Detection

提出SCRiD，用匹配坐标残差、真实条件分数适应与可逆证据交换检测AI视频；仅4个生成器训练，88子集平均ACC 72.72%。

[阅读原文](https://arxiv.org/abs/2611.24524)

## 内容

arXiv:2611.24524v2 Announce Type: replace
Abstract: Generalizable AI-generated video detection remains challenging because natural motion and content variations can resemble synthesis artifacts, making isolated video discrepancies unreliable indicators of authenticity. To address this challenge, we propose Spatial and Contextual Reference-informed Detection (SCRiD), a framework that interprets video variations through complementary spatial and contextual references. Specifically, we introduce Matched-Coordinate Residual Response (MCR) to characterize temporal residual associations under motion and coordinate references with matched subpixel sampling conditions. We further develop Real-Conditioned Score Adaptation (RCSA), which learns a content-conditioned denoising reference from authentic videos and probes its responses across multiple noise scales and quality views to guide feature adaptation. To integrate these complementary sources of evidence, we design Reversible Evidence Exchange (REE) to enable information exchange through reversible symplectic updates. We train SCRiD using synthetic videos from only 4 generators and evaluate it across 88 generator or task subsets spanning 6 benchmarks. Our method achieves average ACC and AP of 72.72% and 74.23%, respectively, outperforming the strongest baseline by 3.24 and 0.81 percentage points. Ablation and robustness experiments further validate the effectiveness of the proposed components and the stability of SCRiD under common post-processing operations.
