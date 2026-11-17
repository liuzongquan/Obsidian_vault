---
title: "SynthDCB: World Distillation for Scalable Device Control Benchmarking"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18639"
tags: ["SynthDCB", "设备控制", "基准测试"]
---

# SynthDCB: World Distillation for Scalable Device Control Benchmarking

提出SynthDCB，用世界蒸馏构建可执行设备控制基准，覆盖114类设备与2560个测试任务，最佳模型Pass@1为68.2%。

[阅读原文](https://arxiv.org/abs/2611.18639)

## 内容

arXiv:2611.18639v1 Announce Type: cross
Abstract: Scaling device-control evaluation requires scaling both the worlds agents interact with and the tasks they must solve. We introduce SynthDCB, a scalable benchmark for environment awareness and device control built through world distillation. World distillation transforms knowledge of device behaviors, interaction constraints, and environmental effects into modular executable components, which are composed into interactive worlds with explicit states, actions, and temporal dynamics. A unified capability representation connects tool discovery, world execution, and task synthesis, allowing new capabilities to enter evaluation through a shared construction pipeline. SynthDCB instantiates Home, Car, and Phone domains with 114 device classes, 1,166 functions, and 95 events, supporting five task families with 32 subtypes. The stateful design enables task validation and agent evaluation through state correctness and tool-call traces. We evaluate seven models on 2,560 test tasks; the best achieves 68.2% Pass@1. Error analysis reveals challenges in answer delivery, feasibility diagnosis, and temporal coordination. Construction experiments demonstrate scalability across domains and token efficiency: world distillation reduces token consumption by 0.9-66.0% and 46.2-92.5% relative to Codex with low and xhigh reasoning effort, respectively, while achieving broader capability coverage. SynthDCB makes executable world construction the basis of scalable device-control benchmarking, connecting an expanding space of capabilities and interactions to verifiable agent evaluation.
