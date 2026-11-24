---
title: "TOGO: Take One Image Editor, Get One Video Editor for Free"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28397"
tags: ["TOGO", "视频编辑", "编辑速度"]
---

# TOGO: Take One Image Editor, Get One Video Editor for Free

训练免将图像编辑器编辑速度注入视频采样，FiVE-Bench编辑成功率由47.0%升至65.6%。

[阅读原文](https://arxiv.org/abs/2611.28397)

## 内容

arXiv:2611.28397v1 Announce Type: new
Abstract: Instruction-based image editors are trained on millions of edit pairs and follow instructions far more reliably than current video editors. We show that this ability can be transferred to video editing without any training. Our key observation is that a growing number of image editors and video generators share the same latent space. Their velocity fields can therefore be combined at sampling time: the difference between the editor's velocity under the instruction and under a neutral prompt, which we call the \emph{edit velocity}, can be added to the sampler of a video model. Added naively, however, it blurs the video, alters the background and flickers. An analysis of the edit velocity explains why. It is small and reliable only at coarse scales and high noise levels, not concentrated on the edited object, and uncorrelated across frames. From these properties, we derive a simple guidance operator that amplifies the edit velocity and restricts it in noise level, space, and time. The video model then turns the incoherent per-frame signal into a temporally coherent edit. Our method, TOGO, combines Qwen-Image-Edit with the Wan2.1 video model without training or fine-tuning. On FiVE-Bench, it raises the edit success rate from 47.0\% (the same video model without the editor) to 65.6\%, above the best published method (59.2\%). At the same time, it maintains the background PSNR and obtains the best LPIPS and SSIM of all methods. Because the video editor is assembled at inference time, it can be upgraded to any newer image editor that shares the latent space with no cost.
