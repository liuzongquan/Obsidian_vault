---
title: "POSEIDON: Scaling Training Environments for Scientific Agents from Code Repositories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32448"
tags: ["POSEIDON", "训练环境", "科学 Agent"]
---

# POSEIDON: Scaling Training Environments for Scientific Agents from Code Repositories

论文提出 POSEIDON 流水线，从科学代码库自动生成可验证训练环境，构建含 97659 个环境的 Pearl 集合，Qwen3.5 训练后在六个科学 Agent 基准稳定提升。

[阅读原文](https://arxiv.org/abs/2610.32448)

## 内容

arXiv:2610.32448v1 Announce Type: new
Abstract: Training environments remain a major bottleneck for agents in data-driven scientific discovery. Existing collections of executable and verifiable training environments are small, and their construction remains difficult to scale. To address this limitation, we introduce Poseidon, an automated pipeline for generating diverse, verifiable training environments from scientific code repositories at scale. From the same repository budget, Poseidon extracts nearly 10 times as many training environments as a prior approach by decomposing scientific workflows into four complementary task types: Reproduction, Subflow, Completion, and Correction, where each type targets a distinct capability for scientific research. A recursive improvement loop further refines failed candidates and recovers otherwise discarded environments. Using Poseidon, we construct Pearl, a collection of 97,659 executable and verifiable environments from 7,110 public repositories spanning 10 scientific disciplines. To the best of our knowledge, Pearl is the largest and most broadly multidisciplinary collection of scientific-agent training environments to date. Qwen3.5 models (9B, 27B, and 35B-A3B) trained on Pearl achieve consistent gains across six challenging scientific-agent benchmarks. Overall, the scale and diversity of Pearl offer opportunities for training scientific discovery agents.
