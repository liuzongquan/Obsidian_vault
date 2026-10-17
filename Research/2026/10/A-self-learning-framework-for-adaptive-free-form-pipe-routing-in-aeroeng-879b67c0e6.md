---
title: "A self-learning framework for adaptive free-form pipe routing in aeroengines"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2504.03669"
tags: ["SLPR", "管路布线", "PPO"]
---

# A self-learning framework for adaptive free-form pipe routing in aeroengines

基于PPO的自学习方法优化航空发动机自由曲面管路布线，静态与动态设计环境下均优于三个代表性基线。

[阅读原文](https://arxiv.org/abs/2504.03669)

## 内容

arXiv:2504.03669v2 Announce Type: replace-cross
Abstract: Pipe routing is a highly complex, time-consuming, and no-deterministic polynomial-time hard (NP-hard) problem in aeroengine design. Despite extensive research efforts in optimizing constant-curvature pipe routing, the growing demand for free-form pipes poses new challenges. Dynamic design environments and fuzzy layout rules further impact the optimization performance and efficiency. To tackle these challenges, this study proposes a self-learning-based method (SLPR) for optimizing free-form pipe routing in aeroengines. The SLPR is based on the proximal policy optimization (PPO) algorithm and integrates a unified rule modeling framework for efficient obstacle detection and fuzzy rule modeling in continuous space. Additionally, a potential energy table is constructed to enable rapid queries of layout tendencies and interference. The agent within SLPR iteratively refines pipe routing and accumulates the design knowledge through interaction with the environment. Once the design environment shifts, the agent can swiftly adapt by fine-tuning network parameters. Comparative tests reveal that SLPR ensures smooth pipe routing through cubic non-uniform B-spline (NURBS) curves, avoiding redundant pipe segments found in constant-curvature pipe routing. Results in both static and dynamic design environments demonstrate that SLPR outperforms three representative baselines in terms of the pipe length reduction, the adherence to layout rules, the path complexity, and the computational efficiency. Furthermore, tests in dynamic environments indicate that SLPR eliminates labor-intensive searches from scratch and even yields superior solutions compared to the retrained model. These results highlight the practical value of SLPR for real-world pipe routing, meeting lightweight, precision, and sustainability requirements of the modern aeroengine design.
