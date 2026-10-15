---
title: "Box-WAM: Box Trajectories as Compact State Representations for World Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17526"
tags: ["Box-WAM", "包围盒轨迹", "世界动作模型"]
---

# Box-WAM: Box Trajectories as Compact State Representations for World Action Models

提出BoxWAM，用时序包围盒轨迹替代稠密未来帧作为世界动作模型的紧凑状态表示。

[阅读原文](https://arxiv.org/abs/2610.17526)

## 内容

arXiv:2610.17526v1 Announce Type: cross
Abstract: World action models (WAMs) are a category of policy models that ex- plicitly predict both actions and future world states. They have been shown to outperform action-only models across various robotic manipulation tasks. How- ever, representing the future with full-frame video prediction can be computation- ally expensive during both training and inference. This raises a central question: what compact state representation preserves the planning and supervision bene- fits of future prediction? In this paper, we propose BoxWAM, which replaces dense future frames with oriented bounding box trajectories of task-relevant ob- jects. By explicitly imagining object-centric future motion, our method provides a lightweight prediction target that captures the key physical changes induced by robot actions. We show that box trajectory prediction substantially reduces com- putational cost while improving action prediction performance, suggesting that object-centric compact states can serve as an efficient alternative to video-based world action modeling for robotic manipulation. Result videos can be found on https://box-wam.github.io
