---
title: "CARGO: Camera-frame Adaptation by Relational Global distillatiOn"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.01589"
tags: ["CARGO", "相机坐标系", "点云适配"]
---

# CARGO: Camera-frame Adaptation by Relational Global distillatiOn

CARGO用130万参数适配器对齐局部与全局点云特征，无需位姿与重力即在ScanNet上大幅提升mIoU。

[阅读原文](https://arxiv.org/abs/2610.01589)

## 内容

arXiv:2610.01589v2 Announce Type: replace
Abstract: Depth sensors and feed-forward reconstruction now yield 3D point clouds from a single view, but as partial observations in camera coordinates, unlike the complete world-frame scenes that 3D encoders are pretrained on. On ScanNet, a frozen Sonata encoder with a linear probe drops from 72.47 mIoU on full scenes to 2.57 on single camera-coordinate frames, while the same frames in world coordinates still reach 67.45: the collapse stems mainly from the coordinate frame and then from missing geometry. Concerto fails in the same way, and gravity estimated from the image recovers only 41.64.
We propose CARGO, which trains a 1.3M-parameter adapter using only paired partial and global point clouds, keeping the encoder and global probe frozen. One loss aligns each partial-view feature with the global feature of the same point, a second matches its similarities to features sampled from the full scene. At inference, CARGO takes a single camera-coordinate view, with no pose or gravity, and one adapter serves both the ScanNet-20 and ScanNet200 probes.
Without pose or gravity, CARGO reaches 65.46 mIoU on ScanNet-20, and its Gram variant 67.27, above ground-truth gravity alignment (66.49) and on par with the ground-truth-pose oracle (67.45). Given gravity, CARGO reaches 68.27, above the oracle that bounds any correction of the input frame. It outperforms label-supervised PEFT on ScanNet-20 with both encoders and on all three benchmarks with Concerto, and in ScanNet $\rightarrow$ ScanNet++ transfer it exceeds fully fine-tuned Sonata (63.44 vs. 56.58).
