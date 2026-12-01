---
title: "Proteus: A Scalable Data Engine for Template-Aligned Clothed Humans"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40830"
tags: ["Proteus", "SMPL-X", "服装人体"]
---

# Proteus: A Scalable Data Engine for Template-Aligned Clothed Humans

提出Proteus数据引擎，将文本生成着装人体转为SMPL-X拓扑资产，用于重建与分割。

[阅读原文](https://arxiv.org/abs/2611.40830)

## 内容

arXiv:2611.40830v1 Announce Type: new
Abstract: Template-aligned clothed human geometry shares the topology and skeletal rig of a parametric body model, establishing dense surface correspondence across identities and making assets directly animatable. This unified representation is well suited for learning clothed human reconstruction, registration, and body estimation models, yet obtaining such data at scale requires tedious and expensive human scanning followed by accurate non-rigid registration. Recent image and 3D generative models can synthesize diverse clothed humans in large numbers, but their outputs have arbitrary topology and lack correspondence to an underlying body. We show that, when carefully annotated and registered to a common body template, generated humans provide strong supervision for a wide range of downstream tasks. To this end, we introduce Proteus, a scalable data engine that converts text descriptions into clothed human assets in a shared, high-resolution SMPL-X topology (SMPL-X-D). Proteus generates full-body images from structured prompts, lifts them to textured 3D assets, annotates their outer surfaces with multi-view semantic labels and 3D body landmarks, and deforms the body template to each surface via coarse-to-fine non-rigid registration. The resulting dataset pairs text, images, textured 3D assets, semantic annotations, and template-aligned clothed surfaces. To validate this supervision, we train downstream models exclusively on Proteus and evaluate them on real-world scans: they generate SMPL-X-D meshes from images and from partial point clouds, acting as feed-forward registration, segment clothed point clouds, and estimate the SMPL-X body from point clouds and from dense template correspondences in images. Across these tasks, models trained only on Proteus perform on par with, and in several settings outperform, existing task-specific methods.
