---
title: "CPU-ARC: Agentic Reasoning Caching for on-CPU Reasoning Reuse"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09891"
tags: ["CPU-ARC", "推理缓存", "成本降低"]
---

# CPU-ARC: Agentic Reasoning Caching for on-CPU Reasoning Reuse

提出从LLM推理轨迹构建CPU可执行推理缓存ARC，数学与科学任务性能持平前沿模型且调用成本低16-291倍。

[阅读原文](https://arxiv.org/abs/2611.09891)

## 内容

arXiv:2611.09891v1 Announce Type: new
Abstract: Large language models reinvent the wheel all the time. They conflate task-solving with the execution of the solutions, which forces them to solve every problem from scratch. We show that once a task has been reasoned through, the application of its solution to a new problem instance can be done very efficiently and with little involvement from language models. We introduce agentic reasoning caching, a method for constructing robust CPU-executable agentic reasoning caches (ARCs) from LLM reasoning traces. ARCs show on-par performance with frontier LLMs across a range of difficult mathematical and scientific tasks, are fully explainable, continually trainable, robust to input perturbations, and 16-291x cheaper to invoke than the source model.
