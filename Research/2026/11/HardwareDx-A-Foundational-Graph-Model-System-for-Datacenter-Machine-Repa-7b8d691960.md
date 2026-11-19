---
title: "HardwareDx: A Foundational Graph Model System for Datacenter Machine Repairs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23398"
tags: ["HardwareDx", "图基础模型", "停机降18.3%"]
---

# HardwareDx: A Foundational Graph Model System for Datacenter Machine Repairs

谷歌HardwareDx用图基础模型诊断硬件，生产GPU停机降18.3%、TPU降16.1%。

[阅读原文](https://arxiv.org/abs/2611.23398)

## 内容

arXiv:2611.23398v1 Announce Type: new
Abstract: The rapid scale-up of AI infrastructure has made datacenter reliability a cornerstone of the cloud business economy. Since hardware failures in hyper-scale AI clusters can stall multi-million dollar training workloads, the downtime of individual machines can cause outsized economic losses. Minimizing machine downtime, therefore, is more important than ever.
To address this, we present Hardware Diagnoser (HardwareDx), an AI-driven hardware diagnosis system that applies a graph foundation model approach to automated datacenter maintenance. It allows a single model to diagnose many platforms and accelerate onboarding of new hardware products. Deployed at production scale at Google, HardwareDx yields substantial efficiency gains across diverse compute architectures. Real-world evaluations demonstrate that it reduces production downtime by 18.3% on GPU platforms and 16.1% on TPUs. Furthermore, it significantly accelerates hardware deployment, cutting quality assurance (QA) time by 28.3% for GPUs and 25.1% for TPUs. These results establish HardwareDx as a field-tested solution for maximizing the reliability and cost efficiency of next generation AI fleets.
