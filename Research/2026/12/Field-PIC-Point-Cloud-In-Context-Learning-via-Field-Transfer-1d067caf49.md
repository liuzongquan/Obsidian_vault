---
title: "Field-PIC: Point Cloud In-Context Learning via Field Transfer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00937"
tags: ["Field-PIC", "点云上下文学习", "ShapeNet"]
---

# Field-PIC: Point Cloud In-Context Learning via Field Transfer

提出Field-PIC，用位移场表示示例操作实现点云上下文学习，统一处理部件删除、合并与分割去噪组合任务，并发布ShapeNet In-Context Rules基准。

[阅读原文](https://arxiv.org/abs/2612.00937)

## 内容

arXiv:2612.00937v1 Announce Type: new
Abstract: Point cloud in-context learning enables a single model to perform multiple tasks from example prompts. However, strong performance on training tasks does not establish whether a model can follow prompts that specify new operations or task combinations. We address this challenge with Field-PIC, which explicitly represents the demonstrated operation as a field specifying each point's displacement, whether it is retained, and its label. Learned point-to-point correspondences transfer the field to the query, providing a common mechanism for geometric changes, point deletion, and labelling. Using this formulation, a single model performs prompt-defined part removal and merging and combines separately learned tasks, pairing segmentation with denoising or reconstruction. We introduce ShapeNet In-Context Rules to evaluate prompt-defined editing and task composition. On this benchmark, Field-PIC outperforms existing in-context models, including variants retrained on the training data used for Field-PIC. It also improves reconstruction, denoising, and registration over prior methods on ShapeNet In-Context and two out-of-domain benchmarks. Code: https://github.com/xiechun298/Field-PIC | Project page: https://xiechun298.github.io/Field-PIC/
