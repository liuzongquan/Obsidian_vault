---
title: "Reliable Recursive Memory for Causal Multi-scale Video Polyp Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30568"
tags: ["STREAM", "息肉分割", "递归记忆"]
---

# Reliable Recursive Memory for Causal Multi-scale Video Polyp Segmentation

提出STREAM流式视频息肉分割，用递归槽记忆和可靠性写入降低长历史成本，Dice提升至85.7%。

[阅读原文](https://arxiv.org/abs/2611.30568)

## 内容

arXiv:2611.30568v1 Announce Type: new
Abstract: Video polyp segmentation (VPS) is essential for computer-aided colonoscopy, as it localizes and tracks polyps frame by frame. However, VPS remains challenging because polyps resemble the mucosa and change quickly in scale, which calls for history beyond a short clip, and because blur, specular highlights, and occlusion often degrade only part of a frame. Existing methods keep history as whole frames, so their cost grows with the history length, and a partly degraded frame carries its degraded content to later predictions. To address these issues, we propose STREAM, a streaming framework for VPS that extends the causal multi-scale aggregation (CMA) of our conference work from a fixed clip to an online stream. STREAM introduces a Recursive Slot Memory (RSM) that summarizes multi-scale features and soft foreground and background cues into a constant number of slots, which the current features read and pass to CMA, supplying long-range history at a constant cost. Furthermore, we design Reliability-Aware Slot Writing (RASW), which estimates a pixel-level quality map from the current frame, supervised by its local error, and uses it to control which locations are written into RSM and how much each slot is updated. Experiments on SUN-SEG and CVC-ClinicDB demonstrate that STREAM achieves state-of-the-art performance, improving the Dice of the conference model from 81.3% to 85.7% on the hardest subset while running at 48 FPS with a constant state of 0.32 MB. Code will be released at https://github.com/wangtong627/STREAM.
