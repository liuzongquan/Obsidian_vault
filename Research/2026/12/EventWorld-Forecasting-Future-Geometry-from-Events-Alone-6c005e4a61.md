---
title: "EventWorld: Forecasting Future Geometry from Events Alone"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03691"
tags: ["EventWorld", "事件相机", "几何预测"]
---

# EventWorld: Forecasting Future Geometry from Events Alone

EventWorld仅用事件数据预测未来几何，深度误差较最佳RGB方法降19.1%，零样本迁移低光场景降50.4%。

[阅读原文](https://arxiv.org/abs/2612.03691)

## 内容

arXiv:2612.03691v1 Announce Type: new
Abstract: Recent geometry world models accurately forecast future geometry from RGB videos. However, forecasting depends on scene motion, which RGB frames capture poorly under fast motion and extreme illumination. Event cameras instead respond directly to motion with microsecond temporal resolution and high dynamic range. In this paper, we propose EventWorld, a novel framework that exploits this property to forecast future geometry from events alone. Our key insight is that forecasting geometry requires scene structure and motion rather than appearance, and events alone carry both because they also occur at scene edges. Specifically, EventWorld extracts structure and motion features from events with pretrained encoders. Structure and motion are entangled in events, so EventWorld lets the structure guide how the motion is used. It then predicts future geometry at a queried horizon in a single forward pass. Its training needs no depth or pose labels because events are continuous in time and provide targets at any future horizon. Extensive experiments show that EventWorld reduces the average depth error by 19.1% over the best RGB-based method. When transferred to real low-light scenes without fine-tuning, it reduces this error by 50.4% over an RGB-based geometry world model. Code: https://github.com/yan391/EventWorld.
