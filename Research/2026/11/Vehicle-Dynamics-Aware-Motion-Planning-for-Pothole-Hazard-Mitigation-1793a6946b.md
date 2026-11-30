---
title: "Vehicle-Dynamics-Aware Motion Planning for Pothole-Hazard Mitigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35065"
tags: ["运动规划", "SAC", "坑洞避让"]
---

# Vehicle-Dynamics-Aware Motion Planning for Pothole-Hazard Mitigation

提出车辆动力学感知运动规划，结合SAC课程学习降低坑洞冲击与追尾风险。

[阅读原文](https://arxiv.org/abs/2611.35065)

## 内容

arXiv:2611.35065v1 Announce Type: cross
Abstract: Potholes, recognized as the second most frequent pre-crash event, compromise traffic safety, vehicle structural integrity, and ride comfort. Existing countermeasures, primarily active suspension control and longitudinal speed regulation, struggle to mitigate structural impacts without increasing multi-vehicle conflict risks, particularly rear-end collisions. Leveraging extended preview information on pothole geometry and location through vehicle-to-everything (V2X) communication, this study proposes a vehicle-dynamics-aware motion planning framework incorporating proactive intra-lane lateral maneuvering to extend conventional mitigation strategies. The framework integrates microscopic tire-pothole impact mechanics, vertical quarter-car dynamics, and car-following behaviors within a unified closed-loop simulation environment. Curriculum learning is incorporated into the Soft Actor-Critic (SAC) algorithm to progressively increase task complexity, mitigating training instability caused by abrupt and sparse physical impact penalties. Comprehensive simulations across diverse pothole geometries, preview distances, speed ranges, and car-following interactions validate the framework. For geometrically avoidable hazards, the trained policy executes proactive lateral bypassing, achieving 95.8% impact-load compliance while reducing pothole-passage travel time by approximately 50%. Under unavoidable conditions, adaptive speed regulation achieves 46.7% impact-load compliance while reducing rear-end collisions from 13.3% to 1.7% compared with braking-heavy baselines. These results demonstrate the potential of integrating low-level physical dynamic constraints into motion planning frameworks to enhance localized hazard mitigation.
