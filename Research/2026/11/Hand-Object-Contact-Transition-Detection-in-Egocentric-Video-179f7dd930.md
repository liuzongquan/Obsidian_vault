---
title: "Hand-Object Contact Transition Detection in Egocentric Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13486"
tags: ["第一视角视频", "接触转换", "手物交互"]
---

# Hand-Object Contact Transition Detection in Egocentric Video

提出统一框架检测第一视角视频中手物接触与分离时刻，并发布4021段视频的ContactTransition数据集。

[阅读原文](https://arxiv.org/abs/2611.13486)

## 内容

arXiv:2611.13486v1 Announce Type: new
Abstract: This paper tackles the task of hand-object contact transition detection in egocentric video, which aims to localize the two temporal boundaries of a contact episode: the moment a hand first establishes contact with an object (touch) and the moment contact is released (release). We propose a unified framework that jointly models the interacting hand and object to accurately localize both transition types. The proposed framework augments hand-centric spatiotemporal representations with object-aware features learned directly from the video and introduces a transition-aware event spotting formulation tailored to contact transitions, without relying on external object or hand-object interaction detectors during inference. To support this task, we present ContactTransition, a dataset comprising 4,021 egocentric videos with 8,498 touch and 8,077 release annotations, together with object-of-interest supervision. Experiments demonstrate that the proposed method consistently outperforms strong two-stage and end-to-end event-spotting baselines on both transition types. Finally, we show that detected contact transitions provide effective temporal anchors for downstream egocentric hand-object reasoning.
