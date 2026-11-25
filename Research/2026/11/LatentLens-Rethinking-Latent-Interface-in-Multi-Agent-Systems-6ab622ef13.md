---
title: "LatentLens: Rethinking Latent Interface in Multi-Agent Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31582"
tags: ["LatentLens", "潜在接口", "多智能体通信"]
---

# LatentLens: Rethinking Latent Interface in Multi-Agent Systems

提出LatentLens解耦潜在通信与Agent框架，七个基准上发现加入潜在接口不提升甚至降低准确率，重对齐不兼容会显著损害性能。

[阅读原文](https://arxiv.org/abs/2611.31582)

## 内容

arXiv:2611.31582v1 Announce Type: cross
Abstract: Latent interfaces let agents in a multi-agent system communicate through continuous representations rather than decoded text. Prior work reports performance and efficiency gains, but neither separates latent communication from the agent harness nor examines its internal components, leaving its actual contribution unclear. We propose LatentLens, a framework that decouples the latent interface at two levels: externally from the agent harness, to measure its contribution to overall performance (RQ1), and internally into realignment compatibility, information accessibility, and propagation dynamics, to identify the benefits and limitations of each (RQ2). Across seven benchmarks with Qwen3 models, adding the latent interface to the same harness does not improve and can even substantially degrade accuracy. Internally, latent representations retain some domain information, but incompatible realignment can substantially degrade performance, and repeated latent steps can amplify representation-level failures. Thus, while latent representations may preserve information, they do not necessarily ensure effective communication, which also requires compatible realignment, information accessibility, and stable propagation.
