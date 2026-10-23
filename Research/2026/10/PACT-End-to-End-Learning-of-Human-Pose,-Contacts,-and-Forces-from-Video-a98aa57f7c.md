---
title: "PACT: End-to-End Learning of Human Pose, Contacts, and Forces from Video"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.00451"
tags: ["PACT", "接触力估计", "ForceWall"]
---

# PACT: End-to-End Learning of Human Pose, Contacts, and Forces from Video

端到端从单目视频联合估计人体姿态、接触与接触力，并发布带力传感器真值的真实攀岩基准ForceWall。

[阅读原文](https://arxiv.org/abs/2610.00451)

## 内容

arXiv:2610.00451v3 Announce Type: replace-cross
Abstract: Human motion, environmental contacts, and interaction forces are governed by common physical laws, yet existing approaches typically separate visual pose reconstruction from contact and force estimation. This separation limits joint reasoning and can propagate errors between stages. We introduce PACT, an end-to-end model that jointly learns to estimate human pose, contacts and contact forces from monocular video. Our approach augments a human reconstruction foundation model with learnable contact-force tokens and a temporal transformer that integrates visual features with world-space motion. Joint prediction heads refine human poses and estimate contacts and forces, while physics-based supervision encourages consistency between the reconstructed motion and interaction forces. To address the scarcity of force annotations, we develop a data annotation pipeline that combines contact labeling with physics-based motion and force optimization, producing training supervision from synthetic and real-world videos. We also introduce a real-world climbing benchmark ForceWall with climbing videos and corresponding ground-truth contact forces obtained from the force sensors. Experiments demonstrate state-of-the-art contact and force estimation, outperforming staged reconstruction approaches and generalizing to interactions beyond the training distribution. These results support end-to-end joint learning as an effective approach to recovering human motion and physical interactions from video.
