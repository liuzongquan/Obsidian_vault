---
title: "MoRE: Motion-Regularized Encoding for Articulated 3D Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30337"
tags: ["MoRE", "关节建模", "铰接3D生成"]
---

# MoRE: Motion-Regularized Encoding for Articulated 3D Generation

提出运动正则化关节编码，用解码关节带动锚点运动约束单图铰接物体生成。

[阅读原文](https://arxiv.org/abs/2610.30337)

## 内容

arXiv:2610.30337v1 Announce Type: new
Abstract: Generating an articulated object from a single image requires recovering both its appearance and the mechanism governing its parts. A compact encoding of joint attributes does not by itself ensure that reconstruction preserves the resulting motion. We present MoRE, Motion-Regularized Encoding for articulated 3D generation. MoRE represents coordinate-aligned joint lines with axis classification and two axis-orthogonal Pl\"ucker moment coefficients, removing the arbitrary choice of an origin along the axis. During representation learning, decoded joint hypotheses are used to move corresponding three-dimensional anchors, and their motions are compared with those of annotated joints. A differentiable expectation over joint types and axis directions couples attribute reconstruction to the motion it induces. An image-conditioned flow learns the resulting functional latents, while a multi-state-adapted Gaussian model supplies appearance. At inference, recovered part assignments and joints articulate a single set of rest-pose Gaussians without regenerating the object for each state. Experiments on PartNet-Mobility and ACD show stronger part-box agreement, articulated-state geometry and visual similarity than the compared baselines, while joint prediction reduces axis, origin and range errors relative to ArtiLatent. Controlled ablations support the joint-line encoding and show that motion supervision reduces anchor-motion error. Code and pretrained checkpoints will be released in the future.
