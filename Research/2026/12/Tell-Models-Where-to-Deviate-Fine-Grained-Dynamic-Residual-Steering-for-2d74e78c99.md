---
title: "Tell Models Where to Deviate: Fine-Grained Dynamic Residual Steering for Mitigating Hallucinations in Large Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38994"
tags: ["DARES", "LVLM幻觉", "残差引导"]
---

# Tell Models Where to Deviate: Fine-Grained Dynamic Residual Steering for Mitigating Hallucinations in Large Vision-Language Models

提出DARES，用视觉注意力差异指标做动态残差引导，在五种LVLM和四个幻觉基准上减少物体幻觉。

[阅读原文](https://arxiv.org/abs/2611.38994)

## 内容

arXiv:2611.38994v1 Announce Type: cross
Abstract: Object hallucination in large vision-language models (LVLMs) severely hinders their reliable deployment. Existing methods primarily rely on contrastive decoding and coarse-grained steering, yet they often lack fine-grained visual steering to adapt evolving visual attention across generation steps and representational differences across layers. To explore the in-depth causes of hallucinations and address this limitation, we propose a novel attention-dynamics-aware metric, Visual Attention Discrepancy (VAD), and reveal how visual deviation patterns vary across layers and heads. Besides, guided by these findings, we design an effective Dynamic Discrepancy-Aware Residual Steering framework, i.e., DARES, to achieve fine-grained visual steering in a training-free manner. Specifically, we first propose Discrepancy-Aware Adaptive Gating (DAAG), which combines shallow-layer visual attention discrepancy with generation history, to determine when to intervene. Then, we develop the Grounded Visual Deviation Steering (GVDS) to achieve token-level and layer-adaptive steering. Furthermore, a Dimension-wise Guidance Modulation (DGM) is introduced to coordinate the steering direction between the attention update and complete residual injection. Finally, extensive experiments and comparisons are conducted on five dominant LVLMs and four hallucination benchmarks. The results demonstrate that our DARES effectively reduces object hallucinations and exhibits promising performance across different models.
