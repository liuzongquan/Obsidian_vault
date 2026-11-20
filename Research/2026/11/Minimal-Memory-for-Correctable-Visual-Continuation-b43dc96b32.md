---
title: "Minimal Memory for Correctable Visual Continuation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25675"
tags: ["可修正续绘", "紧凑档案记忆", "信息论界"]
---

# Minimal Memory for Correctable Visual Continuation

给出可修正视觉续绘所需内存的稀疏与稠密界，并提出CAM几何摘要存储方法。

[阅读原文](https://arxiv.org/abs/2611.25675)

## 内容

arXiv:2611.25675v1 Announce Type: new
Abstract: Given past images and known actions, visual continuation generates future frames from one evolving scene state. Keeping this state revisable matters when an object reappears or a later view changes an earlier interpretation. Once past images cannot be replayed, a summary sufficient for current rendering can lose candidates needed after correction. We establish matching sparse and dense bounds on the bits needed for later correction under stable observations and bounded disagreement. For static streams at the stated smoothness and margin scales, correction incurs at least logarithmic overhead in one dimension and polynomial overhead in higher dimensions. Coherent Archive Memory (CAM) stores geometric summaries with exact updates under clipped expansion and coordinate assignments, then uses historical existence constraints to select one state for all requested frames. Exhaustive photographic tests show strict worst-truth image-risk gains from joint witnesses, while controlled neural continuations recover positions hidden in the current view.
