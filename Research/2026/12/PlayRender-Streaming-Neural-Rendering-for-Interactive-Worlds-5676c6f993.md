---
title: "PlayRender: Streaming Neural Rendering for Interactive Worlds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38025"
tags: ["PlayRender", "神经渲染", "流式生成"]
---

# PlayRender: Streaming Neural Rendering for Interactive Worlds

提出PlayRender流式神经渲染器，由游戏引擎几何代理决定画什么，蒸馏为块因果四步学生，单A100上4.5帧/秒。

[阅读原文](https://arxiv.org/abs/2611.38025)

## 内容

arXiv:2611.38025v1 Announce Type: new
Abstract: Rendering a game simulation into game-quality video with a generative model offers a path toward neural rendering for interactive worlds, provided that the video follows the simulation precisely and is produced as the simulation unfolds. We introduce PlayRender, a streaming neural renderer behind a game engine: the engine rasterizes its untextured 3D proxies and thereby determines what happens, including motion and contacts between characters, and a first frame and reference images of the characters and the scene determine how it looks. A bidirectional teacher learns this control by packing control and target latents into the same frames of a video diffusion transformer, and we distill it into a block-causal four-step student: because control and target share latent frames, one mask makes both causal, so the student generates chunk by chunk from past and present control only, with the references kept as an attention sink. On held-out engine renders of two unseen characters, the student stays within 1.0 dB PSNR of its teacher at 11.7x less time, and a change of control takes effect in the first frame of the next chunk. Over one-minute rollouts the references in its cache reduce appearance drift, and it renders 4.5 frames per second on one A100 and 17, above real time, with one denoising step on three. Released renderers of the same size, not trained on our data, stay 3.7 dB behind it on average, and not only in image quality: where the silhouettes of two characters meet, a pixel measure finds the moving weapon or limb at its frame and place in 68% of the measurable events for our student and in 4 to 14% for them. Where it is a weapon, ten volunteers, blind to the method, find it missing in 16% of their answers for our student and in 51 and 65% for a released model driven by our proxies or by skeletons, although our student shows it fully in only 31% (ground truth: 95%).
