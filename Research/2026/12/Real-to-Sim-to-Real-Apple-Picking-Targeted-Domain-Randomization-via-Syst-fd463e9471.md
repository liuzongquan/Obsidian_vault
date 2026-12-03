---
title: "Real-to-Sim-to-Real Apple Picking: Targeted Domain Randomization via System Identification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03552"
tags: ["苹果采摘", "系统辨识", "Sim-to-Real"]
---

# Real-to-Sim-to-Real Apple Picking: Targeted Domain Randomization via System Identification

提出基于系统辨识的定向域随机化，提升苹果采摘策略的仿真到现实迁移。

[阅读原文](https://arxiv.org/abs/2612.03552)

## 内容

arXiv:2612.03552v1 Announce Type: cross
Abstract: Automated apple harvesting remains a challenging domain for robotics due to large variation in tree structures and deformable branches and stems. While data-driven manipulation strategies offer a promising solution, training robust picking policies requires vast amounts of interaction data that are difficult to obtain for apples that grow seasonally. Simulation provides a scalable alternative for data generation, but existing simulators poorly capture the compliance of real trees, creating a sim-to-real gap that prevents learned policies from being deployed reliably on physical hardware. In this work, we present a deformable apple-picking simulator and learn a force-feedback apple picking policy in simulation. For improved policy learning, rather than unconstrained randomization, we use system identification to estimate a distribution over simulation parameter using data from a physical apple tree proxy. Compared to training on widely randomized environments, policies trained on our identified ranges require $3.1\times$ fewer samples to reach 90\% success rates on the system-identified set in simulation. Further, the learned policy applies reduced wrenches on the primary--spur junction which often fails as compared to manually tuned baselines. We also show zero-shot sim-to-real transfer on a physical proxy, where targeted identification yields faster policies.
