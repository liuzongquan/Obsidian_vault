---
title: "When Slots Compete: Slot Merging in Object-Centric Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.11246"
tags: ["槽合并", "物体中心学习", "Soft-IoU"]
---

# When Slots Compete: Slot Merging in Object-Centric Learning

提出训练期轻量槽合并操作，用Soft-IoU判定重叠并按重心合并，提升DINOSAUR等模型的物体发现与分割。

[阅读原文](https://arxiv.org/abs/2603.11246)

## 内容

arXiv:2603.11246v2 Announce Type: replace
Abstract: Slot-based object-centric learning represents an image as a set of latent slots with a decoder that combines them into an image or features. The decoder specifies how slots are combined into an output, but the structure of the slot set is typically fixed: the number of slots is chosen upfront and slots are only refined. This can lead to multiple slots competing for overlapping regions of the same entity rather than focusing on distinct regions. We introduce slot merging: a drop-in, lightweight operation on the slot set that merges overlapping slots during training. We quantify overlap with a Soft-IoU score between slot-attention maps and combine selected pairs via a barycentric update that preserves gradient flow. Merging follows a fixed policy, with the decision threshold inferred from overlap statistics, requiring no additional learnable modules. Integrating into DINOSAUR, SPOT, and SlotDiffusion, slot merging improves object discovery and segmentation, achieving competitive performance compared with adaptive methods with only minor computational overhead. Its benefits extend to object recognition, set prediction, compositional generation, and slot-level scene editing.
