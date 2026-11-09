---
title: "Left-Right-Consistent Iterative Stereo Matching via Cross-Injection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09458"
tags: ["Cross-Injection", "立体匹配", "左右一致"]
---

# Left-Right-Consistent Iterative Stereo Matching via Cross-Injection

提出轻量Cross-Injection扩展，向迭代立体匹配注入左右不一致线索，显著降低左右视差分歧。

[阅读原文](https://arxiv.org/abs/2611.09458)

## 内容

arXiv:2611.09458v1 Announce Type: new
Abstract: State-of-the-art stereo matching models predominantly predict the disparity of only the left (reference) view. However, applications such as per-eye AR/VR rendering, novel view synthesis, or two-view depth fusion require disparity for both views, and need those two maps to agree. The usual workaround of running the network a second time on the horizontally flipped and swapped pair gives two independent predictions that can be inconsistent, especially on transparent surfaces, in textureless regions, and at occlusion boundaries. We introduce cross-injection (CI), a lightweight extension for iterative (refinement-based) models that can be added to any pretrained left-only iterative matcher. It couples the two passes by injecting the explicit, signed left-right inconsistency as an additional input cue at every step of the refinement stage. We empirically show that CI substantially reduces left-right disagreement on every benchmark (more than halving it on Booster for FoundationStereo), while largely preserving sharp object boundaries. Furthermore, using two state-of-the-art stereo matching models, we show that CI also reduces the single-view disparity error, making it a worthwhile extension even if only left disparity is needed.
