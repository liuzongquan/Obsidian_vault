---
title: "Adaptive Token Allocation for Long Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00990"
tags: ["长视频理解", "视觉token分配", "VLM"]
---

# Adaptive Token Allocation for Long Video Understanding

将长视频理解建模为token分配问题，用贪心子模目标联合决定选帧与分辨率，并做问题自适应加权。

[阅读原文](https://arxiv.org/abs/2612.00990)

## 内容

arXiv:2612.00990v1 Announce Type: new
Abstract: Large vision-language models (VLMs) are increasingly applied to long-video question answering, but inference remains constrained by visual-token cost. Existing methods largely address this challenge through frame selection, choosing which frames to include at a fixed resolution. However, this allocates an equal token budget to every selected frame, even though some frames need high resolution to be useful while others contribute just as well at low resolution. We instead formulate long-video understanding as a token-allocation problem: given a global token budget, assign each candidate frame a token count drawn from a discrete set of levels, where zero tokens means exclusion and higher counts correspond to higher-resolution encoding. Building on a greedy submodular relevance-coverage objective, we generalize its binary, fixed-resolution inclusion to multi-level token allocation: each greedy step applies the resolution upgrade with the largest marginal gain per token, jointly determining which frames to include and at what resolution under a token budget. We further make the relevance-coverage trade-off question-adaptive, using a training-free estimate of how question evidence is distributed across frames and how diverse the video is to set the relevance and coverage weights per question/video pair. Across question types, we find that token-accuracy behavior, and thus the best allocation, varies systematically, which our adaptive weighting is designed to optimize.
