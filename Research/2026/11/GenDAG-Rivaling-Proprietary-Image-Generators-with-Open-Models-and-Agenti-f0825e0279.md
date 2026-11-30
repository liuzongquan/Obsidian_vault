---
title: "GenDAG: Rivaling Proprietary Image Generators with Open Models and Agentic Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36311"
tags: ["GenDAG", "图像生成", "智能体规划"]
---

# GenDAG: Rivaling Proprietary Image Generators with Open Models and Agentic Planning

提出GenDAG智能体框架，用查询自适应DAG规划图像生成，Qwen模型在WISE得88.70。

[阅读原文](https://arxiv.org/abs/2611.36311)

## 内容

arXiv:2611.36311v1 Announce Type: cross
Abstract: Open text-to-image models struggle with requests that leave key content implicit or impose many explicit constraints. Multimodal agents can infer or retrieve this content and verify generated images, but for each request they must decide which operations to run and what information each one receives. We introduce GenDAG, an agentic framework that makes both decisions jointly by synthesizing a query-adaptive directed acyclic graph (DAG) whose edges carry typed intermediate results between operators. Before execution, a checker type-checks every edge and returns diagnostics for repair. After generation, visual checks against stated and inferred requirements guide regeneration. These mechanisms adapt each workflow reliably before execution and ground generation and verification in the same context to catch omissions and errors that detailed prompts miss. Using Qwen-Image-2.1 without fine-tuning, GenDAG scores 88.70 on WISE and 89.32 on T2I-CoReBench, exceeding direct generation with GPT-Image-2 and Nano Banana Pro, while trailing GPT-Image-2 by 1.51 points on GenEval2. Applied to GPT-Image-2, the same agent further improves the generation quality of this strong commercial model. Our project page is: https://a1henu.github.io/GenDAG
