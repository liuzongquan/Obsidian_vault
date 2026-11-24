---
title: "CodecMotion-OAD: Efficient Online Action Detection with Compressed-Domain Motion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.26915"
tags: ["CodecMotion-OAD", "在线动作检测", "运动矢量"]
---

# CodecMotion-OAD: Efficient Online Action Detection with Compressed-Domain Motion

用编解码运动矢量替代光流实现在线动作检测，在THUMOS'14达69.60 mAP并获近2倍GPU加速。

[阅读原文](https://arxiv.org/abs/2610.26915)

## 内容

arXiv:2610.26915v2 Announce Type: replace
Abstract: Online action detection (OAD) recognizes ongoing actions in streaming video, often relying on RGB appearance and optical flow. Codec motion vectors (MVs) provide motion information at low computational cost, but directly replacing Flow with MVs can reduce detection accuracy. Our analysis shows that Flow and MVs capture similar dominant motion patterns; fine-grained motion details contribute less after RGB fusion, but motion still provides complementary cues that RGB alone cannot fully capture, helping maintain detection accuracy. The remaining gap between RGB+Flow and RGB+MV narrows substantially for conditional category identity but persists for action presence, where motion-only predictions provide complementary evidence. We propose CodecMotion-OAD to replace Flow with MVs in existing two-stream detectors. To our knowledge, this is the first use of codec MVs as a Flow substitute in frame-level causal OAD. Its unlabeled motion representation adaptation initializes an MV encoder with Flow-pretrained weights and adapts it through feature alignment. It also employs presence-identity routing to improve action presence estimation using complementary motion-only evidence while preserving the joint detector's conditional category distribution. On IPPP-re-encoded THUMOS'14, CodecMotion-OAD with MiniROAD achieves 69.60 mAP versus 70.39 for RGB+Flow, with 1.99-fold GPU and 11.13-fold CPU decoder-to-prediction speedups.
