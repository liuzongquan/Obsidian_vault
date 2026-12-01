---
title: "CITE: Complementary and Irreplaceable Temporal Evidence for Keyframe Selection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40440"
tags: ["CITE", "关键帧选择", "RVOS"]
---

# CITE: Complementary and Irreplaceable Temporal Evidence for Keyframe Selection

提出CITE，无训练选择查询条件互补关键帧，以五帧提升稀疏RVOS证据覆盖。

[阅读原文](https://arxiv.org/abs/2611.40440)

## 内容

arXiv:2611.40440v1 Announce Type: new
Abstract: Pixel-grounded video-language models enable referring video object segmentation (RVOS), but dense-frame inference is costly, so most systems reason from sparse frames. Existing samplers emphasize uniform coverage or global query-frame relevance and may miss brief evidence for attributes, actions, motion, and spatial relations. We introduce CITE, a training-free, plug-and-play keyframe selector that frames sparse RVOS as query-conditioned complementary frames evidence preservation. CITE decomposes each expression into semantic and motion factors, estimates their framewise support using frozen vision-language features and lightweight temporal cues, and greedily selects five non-redundant frames that balance factor coverage, evidence uniqueness, and visual-temporal diversity. Without modifying or retraining the downstream model, CITE improves full-video grounding across multiple pixel-grounded RVOS backbones and benchmarks, with the largest gains for expressions containing sparse or short-lived discriminative cues. These results establish evidence-preserving selection as an effective route to efficient RVOS, while exposing limitations when dense temporal continuity is essential. Code is at https://github.com/HamadYA/CITE
