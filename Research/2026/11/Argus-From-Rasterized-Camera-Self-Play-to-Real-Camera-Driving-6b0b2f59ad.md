---
title: "Argus: From Rasterized-Camera Self-Play to Real-Camera Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37876"
tags: ["Argus", "自博弈强化学习", "自动驾驶"]
---

# Argus: From Rasterized-Camera Self-Play to Real-Camera Driving

提出Argus相机策略，从栅格自博弈策略继承驾驶技能，仅用25小时对齐即在AlpaSim等基准超过对比方法。

[阅读原文](https://arxiv.org/abs/2611.37876)

## 内容

arXiv:2611.37876v1 Announce Type: new
Abstract: Self-play reinforcement learning (RL) in simulation lets driving scale with compute rather than with logged human data, but learning from scratch takes billions of steps, so observations must be cheap to render. Rasterized camera views show what driving mostly depends on, the road, lanes, road users, and traffic lights, at a fraction of the cost of realistic images, and through a pretrained image encoder such as DINOv3, a real camera image resembles its raster. We present Argus, a camera policy that inherits all of its driving skills from Argus-Raster, a raster policy trained by self-play, interleaved toward the end of its training with single-agent PPO in logged scenes. Only its pretrained image encoder is aligned: it learns to match Argus-Raster's features on a raster twin of the scene, drawn from the perception labels that driving datasets provide. Its driving comes from 5M hours of RL in simulation, so Argus needs little camera data. Aligned on only 2.2 hours of reconstructed camera views of driving scenes, it already beats the best camera planner on AlpaSim PAI, a model trained on 1,800 hours of driving. Aligned on 25 hours of such views, Argus outperforms in closed loop on AlpaSim and HUGSIM every camera policy we compare with, learned by imitation or transferred from self-play, by 5.8 points on PAI and 4.9 on nuPlan, and Argus+, with a larger image backbone, is ahead of every planner it is compared with on AlpaSim, HUGSIM, NavSafe-$\infty$, and Odyssey, with 87.3 on PAI. Project page: https://valeoai.github.io/Argus
