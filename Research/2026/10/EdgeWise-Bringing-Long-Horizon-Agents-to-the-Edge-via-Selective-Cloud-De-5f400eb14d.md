---
title: "EdgeWise: Bringing Long-Horizon Agents to the Edge via Selective Cloud Delegation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17560"
tags: ["EdgeWise", "端云协同", "推理成本降62%"]
---

# EdgeWise: Bringing Long-Horizon Agents to the Edge via Selective Cloud Delegation

提出端云协同框架EdgeWise，本地小模型为主并按步选择性委派云端LLM，SWE-Rebench降本最高62%、Terminal-Bench降34%。

[阅读原文](https://arxiv.org/abs/2610.17560)

## 内容

arXiv:2610.17560v2 Announce Type: replace
Abstract: Complex and long-horizon agent tasks often rely on frontier models deployed in the cloud to achieve strong performance. However, using these models for every step of a long-horizon trajectory incurs substantial inference cost, even though not all steps may require the same level of model capability. In this paper, we find that allocating the LLM to only a small subset of key steps can achieve performance comparable to full LLM execution while significantly reducing inference cost. Motivated by this observation, we propose EdgeWise, an edge-cloud collaboration framework that deploys an SLM on the local device as the primary solver and selectively delegates critical steps to a cloud LLM when stronger model capacity is needed. To enable autonomous delegation without additional models at inference time, we introduce a step-level RL method that jointly optimizes task solving and delegation, with fine-grained credit assignment for individual delegation decisions. We also introduce an external judge-based delegation strategy and use it to systematically investigate key design choices in edge-cloud collaboration, including when to delegate, how delegation decisions should be made, what context should be shared, and how frequently the cloud LLM should be invoked. Experiments show that EdgeWise matches or outperforms pure-LLM execution while reducing inference cost up to 62% on SWE-Rebench and 34% on Terminal-Bench 2.1. We further deploy EdgeWise on a local workstation, demonstrating comparable cost savings in a practical edge-cloud setting.
