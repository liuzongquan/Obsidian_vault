---
title: "Beyond Factual Accuracy: A Benchmark for Evaluating Perspective Alignment in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 69
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25087"
tags: ["PerspectiveBench", "视角对齐", "RAG"]
---

# Beyond Factual Accuracy: A Benchmark for Evaluating Perspective Alignment in LLMs

提出PerspectiveBench基准与视角对齐分数，发现模型能包含目标内容但难以排除未被请求的视角，RAG也无法纠正。

[阅读原文](https://arxiv.org/abs/2610.25087)

## 内容

arXiv:2610.25087v1 Announce Type: new
Abstract: Large Language Models often generate factually correct responses that fail to maintain user-requested perspectives, blending multiple perspectives and forcing users to filter through unwanted information---a perspective control failure that factual accuracy metrics cannot detect. We introduce PerspectiveBench, a benchmark quantifying perspective alignment by constructing scenarios where multiple valid reasoning paths coexist, and propose the Perspective Alignment Score (PAS) to measure adherence to specified perspectives. Experiments reveal that state-of-the-art models successfully include target content but fail to exclude non-requested perspectives. Providing documents through RAG improves factual grounding but does not resolve perspective drift, as models prioritize comprehensive coverage over strict user constraints. Code and data are available at https://github.com/sunghoon014/PerspectiveBench.
