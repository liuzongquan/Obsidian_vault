---
title: "From Recursion to Convolution: Parallel Self-Improvement for Multi-Agent Systems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20891"
tags: ["ConvRSI", "多智能体", "自改进"]
---

# From Recursion to Convolution: Parallel Self-Improvement for Multi-Agent Systems

提出ConvRSI用卷积在潜空间并行化多智能体自改进，MATH-500上提升5.04%并降17.27%推理成本。

[阅读原文](https://arxiv.org/abs/2611.20891)

## 内容

arXiv:2611.20891v1 Announce Type: cross
Abstract: Multi-agent self-improvement enables agents to improve through interaction and feedback. However, sequential dependencies across agents and refinement rounds can propagate errors, increase computational costs, and limit parallelism. Moreover, refining individual features or agents in isolation can overlook their dependencies and restrict collective coordination. To address these challenges, we propose ConvRSI, a framework for parallelizing multi-agent self-improvement through convolution. ConvRSI couples intra-agent convolution, which jointly refines related agent features, with inter-agent graph convolution, which aggregates messages according to the collaboration topology. Both stages operate in latent space, enabling parallel updates without repeatedly decoding and re-encoding intermediate messages. Experiments on MATH-500 show that ConvRSI achieves 5.04% performance improvement while reducing 17.27% inference cost, and 45.11% latency compared with RecursiveMAS. It also supports diverse collaboration patterns by representing their topologies as adjacency matrices. These results demonstrate the potential of convolutional co-evolution for efficient multi-agent self-improvement. Our code and datasets are provided in https://github.com/LYA2333/ConvRSI.
