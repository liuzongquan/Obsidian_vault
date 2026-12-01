---
title: "LOCUS: Causal Support Windows for Attribute Control in Autoregressive Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22867"
tags: ["LOCUS", "属性控制", "自回归生成"]
---

# LOCUS: Causal Support Windows for Attribute Control in Autoregressive Image Generation

提出因果支持窗口分析并设计LOCUS，将潜在优化路由到属性可控窗口，使Janus-Pro的GenEval++准确率从24.6%升至46.8%。

[阅读原文](https://arxiv.org/abs/2611.22867)

## 内容

arXiv:2611.22867v2 Announce Type: replace
Abstract: Autoregressive (AR) image generators struggle to satisfy multiple attribute constraints in a single prompt. Although these attributes are decodable from image-token latents, editing them at test time remains difficult: adding a fixed direction to the prefix can reinforce a requested attribute, yet rarely overrides a conflicting one (e.g., turning a car red despite a prompt for blue). To find where along the image-token sequence an attribute stays controllable, we introduce the causal support profile, which measures how often patching states in a given window flips the rendered attribute. Structural attributes (count, position) are most responsive in early, narrow windows, whereas appearance attributes (color, size, material) respond over later, broader ones. Budget-matched comparisons of early and middle windows confirm that the effective window depends on the attribute, and 2D support maps show that these regions reflect spatial structure rather than raster decode order. Using these profiles, we propose LOCUS (Latent Optimization in Causal Support windows), which diagnoses failed attributes and routes latent optimization to their support windows. With the generator, optimizer, reward, verifier, and token budget held fixed, window placement alone creates a 23.6-point gap in GenEval++ macro accuracy between routed and late windows. Without weight updates, LOCUS raises Janus-Pro's GenEval++ accuracy from 24.6% to 46.8% overall (19.5% to 40.5% on multi-attribute tags). On GenEval, it repairs 48.1% of failures in one rollout (37.4% for prefix optimization) in 14% fewer rounds on average. Code: https://github.com/Huangzjun/LOCUS
