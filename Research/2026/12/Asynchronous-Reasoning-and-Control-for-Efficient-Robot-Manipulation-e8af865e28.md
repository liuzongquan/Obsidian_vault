---
title: "Asynchronous Reasoning and Control for Efficient Robot Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05155"
tags: ["ARP", "异步推理", "机器人操作"]
---

# Asynchronous Reasoning and Control for Efficient Robot Manipulation

提出异步机器人策略ARP与ARP-Agent，让VLM推理与轻量动作专家独立频率运行，RoboLab-120成功率由25.2%升至43.9%。

[阅读原文](https://arxiv.org/abs/2611.05155)

## 内容

arXiv:2611.05155v2 Announce Type: replace-cross
Abstract: Robot manipulation requires both semantic reasoning and timely responses to a changing physical world. Large vision-language models provide the former, but their inference latency can limit the latter when control and task execution must wait for model updates. We present an asynchronous approach that allows reasoning and execution to proceed at independent rates, addressing the resulting challenge of acting on delayed information. At the policy level, Asynchronous Robot Policies (ARP) pair a semantic VLM with a lightweight vision-action expert. The expert combines fresh observations with the VLM's latest available KV-cache memory and is trained to account for memory staleness. At the task level, ARP-Agent extends this principle to long-horizon manipulation: skills continue executing while a planner reasons, and incoming plan revisions are reconciled with ongoing task progress. The system operates locally using publicly available model weights, without external model API calls. Experiments demonstrate improved ARP performance under unexpected object motion and on repeated real-world object transfers. Asynchronous ARP-Agent raises RoboLab-120 success from 25.2% with standalone ARP to 43.9% and achieves 28.4% success on RoboLab-Long. Across RoboLab-120 and RoboLab-Long, asynchronous orchestration reduces planning expenditure while yielding lower success than blocking execution, exposing a trade-off between planning resources and task completion. The project website is at https://arp.insait.ai.
