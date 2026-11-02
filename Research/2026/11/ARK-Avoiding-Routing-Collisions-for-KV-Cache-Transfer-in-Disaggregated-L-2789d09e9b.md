---
title: "ARK: Avoiding Routing Collisions for KV Cache Transfer in Disaggregated LLM Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41160"
tags: ["KV缓存传输", "分离式推理", "大象流调度"]
---

# ARK: Avoiding Routing Collisions for KV Cache Transfer in Disaggregated LLM Inference

提出ARK为大象流做分布式路径预留，协调源端口使并发流哈希分散，中等负载下P95完成时间降低34.0%。

[阅读原文](https://arxiv.org/abs/2610.41160)

## 内容

arXiv:2610.41160v1 Announce Type: cross
Abstract: Disaggregated LLM inference separates the prefill and decode phases across GPU pools, generating massive KV-cache transfers. Because these transfers last hundreds of milliseconds to seconds, they behave as mega elephant flows that dominate link bandwidth utilization. In this regime, stateless ECMP can perform poorly: hash collisions may overload one spine link while leaving others idle, stretching transfer times by seconds. Yet this same persistence makes coordination practical. Since these flows are long-lived, even lightweight one-to-all coordination can be amortized over their lifetime. We present ARK, a distributed elephant-flow path reservation mechanism. ARK coordinates senders to choose source ports whose hashes map concurrent flows onto distinct spines, without requiring switch changes or receiver-side packet reordering. Packet-level RDMA simulations show that ARK reduces mean and P95 FCT by up to 27.3% and 34.0% under moderate load, and further reduces mean TTFT by up to 12.9%.
