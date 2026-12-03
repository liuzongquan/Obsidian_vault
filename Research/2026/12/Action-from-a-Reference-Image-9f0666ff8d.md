---
title: "Action from a Reference Image"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03827"
tags: ["RefWAM", "参考图像", "机器人操作"]
---

# Action from a Reference Image

提出RefWAM用参考图像指定任务，构建JouleClaw数据集并提升语言难描述任务成功率。

[阅读原文](https://arxiv.org/abs/2612.03827)

## 内容

arXiv:2612.03827v1 Announce Type: cross
Abstract: Natural language alone is often insufficient to precisely specify embodied tasks, especially operations such as excavation that lack well-defined target objects. To address this limitation, we employ reference images as a versatile prompting modality for specifying spatial regions, objects, and semantic categories. We present RefWAM, a WAMbased framework that translates reference images into executable actions. Through temporally elastic buffer and stage action trend, the framework integrates an imageediting model with a world-action model (WAM), while goal-state information tracks task progress and informs subsequent planning. To facilitate systematic evaluation of language-underspecified tasks, we build two customized construction machinery platforms, equipped with dedicated sandbox environments and data-collection systems, and introduce JouleClaw. Covering five construction operations, JouleClaw contains 38,232 trajectories amounting to 340.95 hours of data. Extensive experiments on JouleClaw, RoboCasa365, and LIBERO-Plus show that our framework achieves higher task success rates and greater robustness than the evaluated VLA and WAM baselines, with the most pronounced improvements on tasks that cannot be adequately specified through language alone.
