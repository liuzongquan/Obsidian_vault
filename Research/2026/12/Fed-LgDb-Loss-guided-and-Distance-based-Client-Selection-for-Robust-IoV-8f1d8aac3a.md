---
title: "Fed-LgDb: Loss-guided and Distance-based Client Selection for Robust IoV Federated Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02523"
tags: ["联邦学习", "车联网", "客户端选择"]
---

# Fed-LgDb: Loss-guided and Distance-based Client Selection for Robust IoV Federated Learning

提出Fed-LgDb两阶段客户端选择框架，提升车联网联邦学习对对抗攻击的鲁棒性。

[阅读原文](https://arxiv.org/abs/2612.02523)

## 内容

arXiv:2612.02523v1 Announce Type: cross
Abstract: The Internet of Vehicles (IoV) enables connected vehicles to collaboratively support intelligent transportation applications, i.e., cooperative perception, traffic prediction, and autonomous driving. Federated Learning (FL) is a promising paradigm for such networks, allowing vehicles to train global models while keeping raw data local, thus preserving privacy. However, IoV FL systems are highly vulnerable to adversarial attacks, where compromised vehicles manipulate model updates and disrupt the global learning process, affecting system reliability and safety. Ensuring robustness against such attacks is therefore critical. In this paper, we propose Fed-LgDb (Loss-guided and Distance-based Client Selection for Robust IoV Federated Learning), a hierarchical two-stage client selection framework designed to enhance robustness in adversarial settings. In the first stage, the server performs a lightweight loss-guided candidate selection based on previous-round losses, prioritizing statistically representative clients to reduce the candidate search space for subsequent verification before local training. After training, a distance-based second-stage client selection mechanism performs model consistency verification by computing Euclidean distances between client model parameters to select majority-consistent updates for aggregation. This hierarchical design improves robustness while reducing the computational cost of pairwise model comparisons by applying distance-based verification only to the reduced candidate set. Experimental results show that the proposed hierarchical two-stage framework significantly improves robustness over the state-of-the-art methods against various adversarial attacks, i.e., Gaussian, Same-Value, and Sign-Flip, in IoV FL systems.
