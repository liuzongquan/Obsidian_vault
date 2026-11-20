---
title: "PRIO: Pre-trained Representation for Interactive Objects in 4D Worlds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25500"
tags: ["PRIO", "可交互4D物体", "拉格朗日力学"]
---

# PRIO: Pre-trained Representation for Interactive Objects in 4D Worlds

提出PRIO预训练表示，单次前向预测物体构型空间，使4D场景中物体可按物理规律实时交互。

[阅读原文](https://arxiv.org/abs/2611.25500)

## 内容

arXiv:2611.25500v1 Announce Type: new
Abstract: 3D worlds can now be captured, reconstructed, and generated at scale, yet the objects in them stay still: a pressed pillow does not compress, and a pulled door does not swing. Bringing these objects into interactive 4D world models requires a representation of how they can move, deform, and respond physically to user actions in real time. We present PRIO, a pre-trained representation for interactive objects. Given static geometry, PRIO predicts an object-specific configuration space in a single forward pass. This space provides generalized coordinates for Lagrangian mechanics, allowing physical laws and user actions to govern motion. Configurations are linear in these coordinates, allowing the quantities needed by the dynamics to be precomputed. Dynamics then run at interactive rates without further network inference. Pre-trained on diverse 4D trajectories, PRIO learns priors over object configurations that generalize to unseen shapes. It supports meshes, point clouds, and 3D Gaussians, bringing objects in reconstructed and generated scenes into interaction. We demonstrate its use in real-to-sim workflows and robot manipulation. In addition, compared with existing 4D generation methods, PRIO generates dynamics faster and follows user actions more faithfully.
