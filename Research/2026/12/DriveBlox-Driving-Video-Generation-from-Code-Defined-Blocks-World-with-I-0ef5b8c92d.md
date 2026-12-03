---
title: "DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04169"
tags: ["DriveBlox", "驾驶视频生成", "实例级KV缓存"]
---

# DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory

DriveBlox以代码定义积木世界为条件生成驾驶视频，实现实例级KV缓存与精确自车运动控制。

[阅读原文](https://arxiv.org/abs/2612.04169)

## 内容

arXiv:2612.04169v1 Announce Type: new
Abstract: Video generative models promise driving simulators that can render arbitrary traffic scenarios, but this requires both precise control over the scene and consistency across long rollouts. Existing driving generators condition only on traffic participants and road layout, leaving the static world, and with it the ego motion, underspecified, while frame-level memories grow quickly and cannot tell which cached tokens belong to which instance. We present DriveBlox, a driving video diffusion model conditioned on a code-defined blocks world, a controllable abstraction of the world defined in code that a closed-loop coding agent builds from a single image or video. This representation densely specifies both instance motion and the ego trajectory, and enables instance-level KV caching: each instance's tokens are cached from its most complete observations and re-embedded where its block projects when it reappears, attending to far fewer tokens than frame-level caching. DriveBlox achieves the most accurate instance placement and ego-motion control among driving generators with competitive visual quality, faithfully places vehicles performing unseen maneuvers such as spin-outs, and substantially improves the identity consistency of returning vehicles. Project page: https://minseop-kwak.github.io/DriveBlox/.
