---
title: "EgoAfford: A Dataset and Benchmark for Role-Structured Egocentric Affordance Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04533"
tags: ["EgoAfford", "可供性定位", "第一视角"]
---

# EgoAfford: A Dataset and Benchmark for Role-Structured Egocentric Affordance Grounding

发布第一视角角色结构化可供性数据集EgoAfford，并验证角色部位掩码可提升操作策略执行。

[阅读原文](https://arxiv.org/abs/2608.04533)

## 内容

arXiv:2608.04533v2 Announce Type: replace
Abstract: Part-level affordance grounding localizes functional object regions associated with actions. Manipulation also requires distinguishing the roles of multiple participating objects. We introduce EgoAfford, a dataset and benchmark for action-conditioned role-structured grounding from egocentric images. Given a current image and an action instruction, a model segments action-relevant regions for the direct object, instrument, and destination, with empty masks for absent roles. EgoAfford combines real observations drawn from egocentric videos with synthetic observations organized around task states under a shared annotation schema. Training uses 26,250 real and 13,706 synthetic image-action pairs, with a human-reviewed real test set. Evaluations reveal challenges in role assignment and fine-grained localization. EgoAfford training improves MLLM grounding; an 8B-backbone model achieves real-test cIoU comparable to Astra-SAM2 (61.12% vs. 59.78%). We further conduct two manipulation studies in LIBERO-Goal and on a real robot, showing that role-part masks improve learned-policy execution and agentic task completion. Project page: https://egoafford.github.io
