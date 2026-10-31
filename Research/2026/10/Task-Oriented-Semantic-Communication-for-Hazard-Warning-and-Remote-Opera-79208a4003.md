---
title: "Task-Oriented Semantic Communication for Hazard Warning and Remote Operation in Connected Vehicle Platoons"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.06242"
tags: ["语义通信", "车辆编队", "危险预警"]
---

# Task-Oriented Semantic Communication for Hazard Warning and Remote Operation in Connected Vehicle Platoons

提出面向车联网编队的语义与任务导向通信框架，结合实例分割、深度估计与SD-VAE压缩。

[阅读原文](https://arxiv.org/abs/2609.06242)

## 内容

arXiv:2609.06242v2 Announce Type: replace-cross
Abstract: Connected and automated vehicle platoons require reliable dissemination of task-relevant hazard information to enable appropriate downstream responses, with unresolved situations additionally requiring remote human intervention. However, the limited channel bandwidth of V2X communication makes high-volume sensor data transmission challenging, motivating the exchange of only task-relevant information rather than raw sensor data. This paper proposes an integrated semantic and task-oriented communication framework for cooperative hazard response and remote operation in automated vehicle platoons. The framework combines onboard instance segmentation and monocular depth estimation for task-oriented hazard decision-making with Stable Diffusion Variational Autoencoder (SD-VAE)-based semantic scene compression. Task-relevant hazard information and the compact semantic representation are jointly disseminated through a broadcast-based Emergency Semantic Message (ESM) over the existing V2X protocol stack. Evaluation demonstrates that SD-VAE consistently outperforms JPEG and JPEG 2000 on task-relevant reconstruction metrics, exhibiting graceful degradation rather than a sharp cliff effect under low-SINR conditions, demonstrating its feasibility for remote scene reconstruction when human intervention is required. Moreover, an extensive campaign of 7,290 simulation runs shows a low overall inter-vehicle collision rate of 0.99%, with collisions occurring mainly under extreme high-speed and short-gap conditions.
