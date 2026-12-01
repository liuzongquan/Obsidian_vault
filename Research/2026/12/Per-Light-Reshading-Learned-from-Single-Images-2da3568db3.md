---
title: "Per-Light Reshading Learned from Single Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39225"
tags: ["逐灯重光照", "单图分解", "阴影层"]
---

# Per-Light Reshading Learned from Single Images

提出从单张真实图像学习逐灯分解与阴影层，编辑灯参数可在约0.1毫秒内重光照，并构建多光照基准。

[阅读原文](https://arxiv.org/abs/2611.39225)

## 内容

arXiv:2611.39225v1 Announce Type: new
Abstract: To relight a room, you act on lights: switch on a ceiling light, dim a lamp and so on. Relighting a photograph should be the same. Given a single still image, we propose a model that produces a per-light decomposition: it recovers the parameters of each luminaire (light-emitting object, windows included) visible in the scene. Each luminaire has an associated shading layer, computed using physical considerations from the parameters. Editing the parameters -- changing the colour of a light, say -- yields a corresponding edit to the shading layer and so the image, in about 0.1 ms, roughly 20,000 times faster than the fastest method that reports a time. The model is learned from single images of real scenes. Our training uses no rendered scenes, multi-illumination captures or per-light labels, so our model applies to a situation where an agent just observes the world in which it moves. We built a small multi-illumination benchmark of real pictures of real scenes. Extensive experimental comparison using both current image metrics and human preferences reveals that our method outperforms alternatives trained on single-illumination data.
