---
title: "Replay Pruning and Few-Bit Integer Inference for Hardware-Efficient Speed-Sign Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 62
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22811"
tags: ["限速标志识别", "重放剪枝", "INT8推理"]
---

# Replay Pruning and Few-Bit Integer Inference for Hardware-Efficient Speed-Sign Recognition

提出通道重放剪枝与W4A8整数推理的限速标志识别系统，0.72M参数下在车载摄像头数据达95.2%识别率、94帧每秒。

[阅读原文](https://arxiv.org/abs/2610.22811)

## 内容

arXiv:2610.22811v1 Announce Type: new
Abstract: Speed-limit sign recognition on an automotive camera system-on-chip (SoC) must fit a detector and a classifier (the reader) into the memory, arithmetic, and energy budgets of the device. In our two-stage recognizer, the detector, a YOLO-family network with ReLU and hard-sigmoid operators, is compressed by channel replay: an iterative pruning cascade identifies the channels to remove, the recorded deletions are replayed on the original task-trained network, the parent, and one continuous knowledge-distillation recovery follows. On a YOLOv5n, replay removes 60.3% of the parameters at the accuracy of the parent and, in validation mAP50-95 over five matched seeds, outperforms iterative pruning and training from scratch, and its per-step variant (per-step replay) is the most accurate pruning method. On a YOLOv8n, replay and per-step replay outperform every other method and the unpruned parent. The reader, a five-layer CNN with 18k parameters, and the post-processing of the YOLOv5n and YOLOv8n heads use integer arithmetic only. With 4-bit weights and 8-bit activations (W4A8), the reader matches FP32 accuracy in 12.1 KB of on-chip memory, and an executable streaming model reproduces the INT8 class predictions of its runtime on all 9,850 test crops. On a Jetson AGX Orin, INT8 is faster than FP16 only in the implicit formulation of TensorRT, and the replay detector runs fastest on the deep-learning accelerator (DLA). Trained on public data only, the combined system of 0.72 M parameters recognizes 95.2% of the signs of a held-out automotive camera at 90% precision and 94 frames per second.
