---
title: "Seeing Together, Acting Apart: Shared Environmental Understanding for Multi-Robot Navigation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30310"
tags: ["SEER", "多机器人", "共享世界模型"]
---

# Seeing Together, Acting Apart: Shared Environmental Understanding for Multi-Robot Navigation

提出SEER，将多机器人局部观测聚合为共享潜在世界模型并按时空相似度检索，提升多类导航智能体表现。

[阅读原文](https://arxiv.org/abs/2611.30310)

## 内容

arXiv:2611.30310v1 Announce Type: cross
Abstract: Multi-robot embodied systems are typically designed to collaborate by coordinating actions, sharing trajectories, or learning joint policies. We ask a complementary question: can collaboration emerge before decision-making, by first building a shared understanding of the environment? We introduce Shared Environmental Understanding, a policy-agnostic representation that aggregates partial egocentric observations from multiple robots into a shared latent world model. This shifts collaboration from the policy space to the representation space, enabling decentralized decision-making with shared environmental context. To this end, we propose Shared Environment Encoding and Retrieval (SEER), a framework that organizes multi-robot observations into a shared memory, retrieves relevant context via spatio-temporal similarity, and encodes it using a predictive latent world model. The resulting representations are injected into downstream navigation agents as tokens. Experimental results demonstrate that SEER captures action-relevant environmental structure and consistently improves navigation performance across both specialized VLN agents and general vision-language model agents, while preserving single-agent capabilities.
