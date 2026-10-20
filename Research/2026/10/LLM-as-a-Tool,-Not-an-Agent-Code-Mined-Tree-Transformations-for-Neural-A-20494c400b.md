---
title: "LLM as a Tool, Not an Agent: Code-Mined Tree Transformations for Neural Architecture Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.16555"
tags: ["LLMasTool", "神经架构搜索", "树变换"]
---

# LLM as a Tool, Not an Agent: Code-Mined Tree Transformations for Neural Architecture Search

提出LLMasTool，将架构表示为层次树并用LLM辅助树变换，改进NAS探索效率与精度。

[阅读原文](https://arxiv.org/abs/2604.16555)

## 内容

arXiv:2604.16555v2 Announce Type: replace-cross
Abstract: Neural Architecture Search (NAS) aims to automatically discover high-performing deep neural network (DNN) architectures. However, conventional algorithm-driven NAS relies on carefully hand-crafted search spaces to ensure executability, which restricts open-ended exploration. Recent coding-based agentic approaches using large language models (LLMs) reduce manual design, but current LLMs struggle to reliably generate complex, valid architectures, and their proposals are often biased toward a narrow set of patterns observed in their training data. To bridge reliable algorithmic search with powerful LLM assistance, we propose LLMasTool, a hierarchical tree-based NAS framework for stable and open-ended model evolution. Our method automatically extracts reusable modules from arbitrary source code and represents full architectures as hierarchical trees, enabling evolution through reliable tree transformations rather than code generation. At each evolution step, coarse-level planning is governed by a diversity-guided algorithm that leverages Bayesian modeling to improve exploration efficiency, while the LLM resolves the remaining degrees of freedom to ensure a meaningful evolutionary trajectory and an executable generated architecture. With this formulation, instead of fully agentic LLM approaches, our method explores diverse directions beyond the inherent biases in the LLM. Our method improves over existing NAS methods by 0.69, 1.83, and 2.68 points on CIFAR-10, CIFAR-100, and ImageNet16-120, demonstrating its effectiveness.
