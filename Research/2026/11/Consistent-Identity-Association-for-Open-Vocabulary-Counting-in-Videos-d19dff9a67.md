---
title: "Consistent Identity Association for Open-Vocabulary Counting in Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35140"
tags: ["视频计数", "身份关联", "SAM 3"]
---

# Consistent Identity Association for Open-Vocabulary Counting in Videos

提出一致身份关联模块CIA与视频计数基准VCB，减少重复计数，BURST-Count计数MAE降60%。

[阅读原文](https://arxiv.org/abs/2611.35140)

## 内容

arXiv:2611.35140v1 Announce Type: new
Abstract: Open-vocabulary video object counting asks how many distinct instances of a text-specified category appear across a video. Recent approaches combine promptable detection with tracking and count the resulting identities in the video. However, occlusions, re-entry, and fragmented trajectories can cause trackers to issue new identities to objects already counted. To address this issue, we present Consistent Identity Association (CIA), a lightweight association module that decouples identity counting from tracker outputs. Whenever the underlying tracker issues new identities, CIA jointly determines whether the corresponding detections represent new objects, returning instances, or duplicates of active tracks. This consistent identity assignment reduces repeated counting. We also introduce the Video Counting Benchmark (VCB), comprising 951 videos and 1,639 queries, with instance identities for evaluating whether objects are counted once. We instantiate CIA with a frozen SAM 3 tracker and evaluate it on VCB and VideoCount. On BURST-Count, Dance-Count and GMOT-Count, CIA reduces count MAE by 60%, 63% and 13% relative to CountVid, and by 3%, 68% and 19% relative to SAM3Count, respectively. Code is available at https://github.com/Joan947/CIA.
