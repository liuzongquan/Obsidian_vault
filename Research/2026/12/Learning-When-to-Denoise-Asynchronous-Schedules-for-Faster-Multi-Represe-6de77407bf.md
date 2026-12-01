---
title: "Learning When to Denoise: Asynchronous Schedules for Faster Multi-Representation Diffusion Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19662"
tags: ["异步调度", "扩散训练", "FID 1.05"]
---

# Learning When to Denoise: Asynchronous Schedules for Faster Multi-Representation Diffusion Training

提出可学习异步去噪调度，联合多表示流匹配训练，在ImageNet 256上以4倍更少训练达到FID 1.05。

[阅读原文](https://arxiv.org/abs/2606.19662)

## 内容

arXiv:2606.19662v2 Announce Type: replace
Abstract: Multi-representation diffusion models can improve visual synthesis by denoising complementary views of an image, but their performance depends critically on the asynchronous schedule that determines when each representation is denoised. We propose to learn this schedule. Our method formulates asynchronous flow matching over multiple representation spaces and uses a schedule-corrected objective that keeps each representation's local noising-time weights fixed as the schedule changes. We instantiate the schedule with a flexible parametric class that is convex and monotone by construction, and learn it using a fast joint probe with less than 1% additional training compute. On ImageNet $256\times256$, the learned schedule substantially improves both convergence speed and final quality under a matched 675M-parameter XL backbone. With AutoGuidance, our 200-epoch model reaches FID 1.05, matching the 800-epoch SFD-XL baseline with $4\times$ less training. Training to 600 epochs achieves FID 1.02, below the 1.04 of the 1B-parameter SFD-XXL while using fewer parameters. In the unguided setting, our 200-epoch model reaches FID 2.37, already below the best 800-epoch SFD-XL result (2.54) at $4\times$ less training, and improves to FID 2.14 at 600 epochs. Code is available at https://github.com/bsq532087/LWD.
