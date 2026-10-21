---
title: "CodecMotion-OAD: Efficient Online Action Detection with Compressed-Domain Motion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26915"
tags: ["CodecMotion-OAD", "编解码运动矢量", "在线动作检测"]
---

# CodecMotion-OAD: Efficient Online Action Detection with Compressed-Domain Motion

用解码器运动矢量替代光流做在线动作检测，THUMOS'14达68.3 mAP并将解码到预测时间在CPU上加速11.48倍。

[阅读原文](https://arxiv.org/abs/2610.26915)

## 内容

arXiv:2610.26915v1 Announce Type: new
Abstract: Online action detection (OAD) identifies ongoing actions in streaming videos. Many existing OAD systems combine RGB appearance with optical flow, but dense-flow extraction remains a major computational bottleneck. Codec motion vectors (MVs) are available during decoding, avoiding a separate optical-flow computation. On THUMOS'14, optical flow exceeds MVs by 11.2 mAP points with motion-only inputs, whereas the gap narrows to 3.7 points after RGB fusion, with the largest reduction in action-category discrimination. We propose CodecMotion-OAD, which replaces optical flow with decoder-provided MVs while retaining existing temporal detector architectures. Its two-stage training first aligns MV features with a pretrained flow-feature interface without action labels and then trains RGB+MV detectors using ground-truth labels and soft predictions from a frozen RGB+Flow teacher. To the best of our knowledge, this is the first application of codec MVs to frame-level OAD. On THUMOS'14 with MiniROAD, CodecMotion-OAD achieves 68.3 mAP versus 70.9 mAP for matched-distillation RGB+Flow, while reducing decoder-to-prediction processing time by 11.48-fold on CPU and 2.04-fold on GPU.
