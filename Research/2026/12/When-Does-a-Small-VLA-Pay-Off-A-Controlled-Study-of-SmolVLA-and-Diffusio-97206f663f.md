---
title: "When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05650"
tags: ["SmolVLA", "Diffusion Policy", "PushT"]
---

# When Does a Small VLA Pay Off? A Controlled Study of SmolVLA and Diffusion Policy on PushT

控制实验比较SmolVLA与Diffusion Policy在PushT上的表现，适配视觉编码器后SmolVLA成功率68%。

[阅读原文](https://arxiv.org/abs/2612.05650)

## 内容

arXiv:2612.05650v1 Announce Type: new
Abstract: Vision-language-action (VLA) models promise general robot policies built on pretrained vision-language models, but most results come from large GPUs, large datasets and multi-task benchmarks. We ask what a small pretrained VLA is worth on a single narrow task with a consumer GPU. We compare SmolVLA (450M parameters) with Diffusion Policy trained from scratch on PushT, using 100 evaluation episodes on fixed start positions, three training seeds for every headline configuration and paired significance tests. The answer depends on what is held equal and on how each method is configured. At equal training steps SmolVLA wins clearly (42% vs. 10% success) and needs fewer demonstrations. Its default recipe, however, keeps the vision encoder frozen: it collapses under pixel noise and without its training instruction, and at equal training compute Diffusion Policy matches it. Adapting only the vision encoder makes SmolVLA the most accurate and most robust policy in our study (68% success, 54-61% under perturbations) and at least as good as Diffusion Policy at equal compute. Conversely, Diffusion Policy's apparent inference cost disappears with a 10-step DDIM sampler (212 ms per action chunk on a laptop GPU). We release code, configurations and per-episode results.
