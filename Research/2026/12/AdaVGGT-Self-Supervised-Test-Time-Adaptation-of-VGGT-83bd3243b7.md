---
title: "AdaVGGT: Self-Supervised Test-Time Adaptation of VGGT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03732"
tags: ["AdaVGGT", "测试时适应", "LoRA"]
---

# AdaVGGT: Self-Supervised Test-Time Adaptation of VGGT

AdaVGGT推理时以自监督光度与深度一致性优化LoRA，KITTI跟踪平均误差从18.09米降至6.15米。

[阅读原文](https://arxiv.org/abs/2612.03732)

## 内容

arXiv:2612.03732v1 Announce Type: new
Abstract: Feed-forward geometry models reconstruct 3D scenes in a single pass, yet their fixed parameters cannot adapt to the video being processed, allowing scene-specific errors to persist and accumulate over long sequences. Traditional per-scene optimization refines camera poses and scene geometry by enforcing consistency across observed frames, but typically relies on hand-crafted geometric constraints and careful initialization, with substantial iterative computation. We combine pretrained geometric knowledge with scene-specific refinement through AdaVGGT, a self-supervised method for online test-time adaptation. With the VGGT backbone frozen, we jointly optimize lightweight low-rank adaptation (LoRA) parameters in its depth and camera pose heads during inference. Adaptation is supervised directly by the input video through multi-view photometric reprojection and cross-frame depth consistency, requiring no additional offline training, auxiliary datasets, or external optical flow. For long videos, we process overlapping temporal chunks in chronological order, carrying the adapted parameters and optimizer momentum forward from one chunk to the next. Across five real-world and synthetic video benchmarks spanning outdoor, driving, and indoor scenes, AdaVGGT consistently improves camera tracking and depth estimation over the unadapted foundation model. On KITTI Odometry, it reduces VGGT's mean tracking error from 18.09m to 6.15m---a 66% reduction---and outperforms both classical vSLAM baselines and existing test-time optimization methods. These results demonstrate that adapting pretrained geometry models through scene-specific self-supervision improves the accuracy and consistency of video-based 3D reconstruction. Code is available at https://github.com/shaoyaoqw/AdaVGGT.
