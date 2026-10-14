---
title: "Physics-Aware Deepfake Detection via Distance-Speech Consistency"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18485"
tags: ["深度伪造检测", "距离语音一致性", "物理线索"]
---

# Physics-Aware Deepfake Detection via Distance-Speech Consistency

提出物理感知检测器，利用语音能量与说话人距离耦合关系识别动态换脸伪造。

[阅读原文](https://arxiv.org/abs/2610.18485)

## 内容

arXiv:2610.18485v1 Announce Type: new
Abstract: Recent progress in generative models has made talking-head deepfakes highly realistic and easy to create, jeopardizing public trust. However, most audio-visual deepfake detectors rely on lip-speech synchronization and are designed for static, frontal videos, limiting their reliability in dynamic, in-the-wild recordings where the speaker moves and lip cues are degraded or missing. As an alternative, we propose a physics-aware detector for dynamic speaking videos that leverages an acoustic constraint: in real recordings, speech energy varies predictably with speaker-to-camera distance, whereas deepfake generation can break this coupling. Our method combines distance estimates from video with distance-dependent acoustic measures from speech to detect deepfakes. Experiments on in-the-wild benchmarks show that the proposed physical cue is effective in dynamic scenarios, and that it complements lip-sync-based detectors, with a simple ensemble achieving consistent gains across datasets. Codes are available at https://byulharang.github.io/PADD/.
