---
title: "EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35934"
tags: ["EgoMirror", "自我中心视频", "多视角生成"]
---

# EgoMirror: Generating Multi-View Robot Demonstrations from Egocentric Data

提出EgoMirror，将自我中心人类视频转为多视角机器人演示，每任务50条转换数据达57%成功率。

[阅读原文](https://arxiv.org/abs/2611.35934)

## 内容

arXiv:2611.35934v1 Announce Type: cross
Abstract: General-purpose robot learning requires diverse demonstration data, yet collecting such data on physical robots is costly. Egocentric human videos offer a scalable alternative, but converting them into robot demonstrations remains challenging due to the observation gap between human egocentric views and multi-view robotic observations. To bridge this gap, we propose EgoMirror, a framework that converts egocentric human demonstrations into multi-view robot demonstrations. Our multi-view video generation model jointly generates head and wrist videos conditioned on shared 4D scene geometry, robot renderings, and human hand poses. To train this model without collecting human-robot paired data, we construct paired supervision through reverse synthesis, retargeting robot gripper motions into diverse human hand poses and reconstructing 4D scenes. We further develop an end-to-end system that converts VR-collected human videos into multi-view robot demonstrations with robot actions. Experiments on five real-world manipulation tasks show that policies trained on 50 converted human demonstrations per task achieve a 57% average success rate, comparable to 52% with the same number of real-robot demonstrations. Further experiments on spatial and texture editing highlight the potential of EgoMirror for generating diverse robot demonstrations.
