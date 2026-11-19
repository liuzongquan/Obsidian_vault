---
title: "EgoControl: Controllable Egocentric Video Generation via 3D Full-Body Poses"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.18173"
tags: ["EgoControl", "第一视角视频", "姿态控制"]
---

# EgoControl: Controllable Egocentric Video Generation via 3D Full-Body Poses

以3D全身姿态序列控制第一视角视频扩散生成，保持时序一致。

[阅读原文](https://arxiv.org/abs/2511.18173)

## 内容

arXiv:2511.18173v2 Announce Type: replace
Abstract: Egocentric video generation with fine-grained control through body motion is a key requirement towards embodied AI agents that can simulate, predict, and plan actions. In this work, we propose EgoControl, a pose-controllable video diffusion model trained on egocentric data. We train a video prediction model to condition future frame generation on explicit 3D body pose sequences. To achieve precise motion control, we introduce a novel pose representation that captures both global camera dynamics and articulated body movements, and integrate it through a dedicated control mechanism within the diffusion process. Given a short sequence of observed frames and a sequence of target poses, EgoControl generates temporally coherent and visually realistic future frames that align with the provided pose control. Experimental results demonstrate that EgoControl produces high-quality, pose-consistent egocentric videos, paving the way toward controllable embodied video simulation and understanding.
