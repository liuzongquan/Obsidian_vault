---
title: "Memento: Long-Horizon Reasoning in Video Generation by Writing States into Pixels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40215"
tags: ["Memento", "长程视频推理", "像素缓存"]
---

# Memento: Long-Horizon Reasoning in Video Generation by Writing States into Pixels

提出Memento，把推理状态写入像素缓存并分短段生成，4步长程任务成功率从0.16升至0.66。

[阅读原文](https://arxiv.org/abs/2611.40215)

## 内容

arXiv:2611.40215v1 Announce Type: new
Abstract: Video generation models can solve reasoning problems in pixels, but their success collapses as the reasoning horizon - the number of dependent steps a problem takes - grows. A single generation denoises all frames jointly, so no intermediate result is fixed before the steps that depend on it are computed. We propose Memento. Its visible cache renders the hidden state of the process - a running sum, the pose of an object, the velocity of a ball - into the frame. Its chain of passes generates the video in short passes, each conditioned only on the last frame of the previous pass and the unchanged instruction, so every pass starts from a frame that shows everything computed so far and takes only the next step. Memento requires no architectural change, only image-to-video fine-tuning on videos rendered with a task-specific cache; at inference the model receives just the first frame and the instruction, and writes and reads the cache itself. On six procedurally generated tasks in arithmetic, spatial and physical reasoning, with the horizon controlled, Memento raises average success at horizon 4 from 0.16 for standard single-pass generation to 0.66 on Wan2.2-TI2V-5B, and retains 0.54 at horizon 8, where the single pass falls to 0.07; the gains at horizon 4 carry over to LongCat-Video. Gains are largest where a plain frame hides the whole state and smallest on the physical tasks, where it hides only the velocity. With the training instances and the number of frames held fixed, the cache without the chain and the chain without the cache both fall short of Memento on every task and on both base models tested.
