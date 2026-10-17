---
title: "ACEdit: Stable Multi-Turn Image Editing via Asymmetric Conditioning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22328"
tags: ["ACEdit", "多轮图像编辑", "自强制训练"]
---

# ACEdit: Stable Multi-Turn Image Editing via Asymmetric Conditioning

ACEdit用自身输出轨迹加教师蒸馏与非对称条件训练，缓解多轮图像编辑的质量累积退化。

[阅读原文](https://arxiv.org/abs/2610.22328)

## 内容

arXiv:2610.22328v1 Announce Type: cross
Abstract: Image editing models produce impressive results for individual edits, but their quality often deteriorates over multiple editing turns. Each editing turn introduces small distribution shifts that accumulate over successive edits, creating a gap between the input distributions encountered during the editor's original training and multi-turn inference. We introduce a training scheme that makes multi-turn image editing stable under this accumulating distribution shift. A key is to force the editor to operate on its own outputs from previous editing turns during training, bringing the principle of Self-Forcing to image editing. The main challenge is that self-generated editing trajectories deviate from ground-truth trajectories, making direct supervision unreliable. We address this challenge through a distillation objective that leverages a teacher image editor to provide a reliable training signal when the model operates on its own previous outputs. We introduce an asymmetric conditioning scheme: while the student performs edits sequentially on its own outputs, the teacher remains anchored to the original clean image and receives a compound editing instruction. Experiments show substantially reduced degradation over long multi-turn sequences while maintaining editing quality and instruction adherence.
