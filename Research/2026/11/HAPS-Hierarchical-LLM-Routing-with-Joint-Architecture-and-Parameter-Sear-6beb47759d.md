---
title: "HAPS: Hierarchical LLM Routing with Joint Architecture and Parameter Search"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.05903"
tags: ["HAPS", "LLM路由", "LoRA"]
---

# HAPS: Hierarchical LLM Routing with Joint Architecture and Parameter Search

论文提出分层LLM路由框架HAPS，同时选择模型架构并由低层路由器生成输入条件LoRA参数，在推理与知识密集基准上优于强路由基线。

[阅读原文](https://arxiv.org/abs/2601.05903)

## 内容

arXiv:2601.05903v2 Announce Type: replace
Abstract: Large language model (LLM) routing aims to exploit the specialized strengths of different LLMs for diverse tasks. However, existing approaches typically focus only on selecting LLM architectures, treating candidate models as fixed while overlooking parameter adaptation, which can substantially affect task performance. In this paper, we introduce HAPS, a hierarchical LLM routing framework that jointly searches over model architectures and parameters. Specifically, a high-level router selects among candidate LLM architectures, while a low-level router generates input-conditioned LoRA parameters for the selected architecture, expanding each candidate from a single fixed behavior into a region of reachable behaviors. The low-level router is built on the backbone of the high-level router, so that architecture selection and parameter generation share a common representation of the prompt. We further optimize the whole framework with a reinforcement learning objective. Extensive experiments show that HAPS consistently outperforms strong routing baselines across reasoning- and knowledge-intensive benchmarks, with analyses of its components, design choices, scalability, cost, and mixed open- and closed-source deployment further demonstrating the robustness of these gains. Our code is available at https://github.com/zihangtian/HAPS.
