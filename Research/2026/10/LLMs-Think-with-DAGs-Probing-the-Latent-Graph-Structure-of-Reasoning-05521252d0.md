---
title: "LLMs Think with DAGs: Probing the Latent Graph Structure of Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.17593"
tags: ["DAG探针", "推理结构", "激活引导"]
---

# LLMs Think with DAGs: Probing the Latent Graph Structure of Reasoning

提出推理DAG探针，发现逻辑、数学与代码任务中DAG结构编码于中间层，且朝真实DAG引导激活可纠正部分错误生成。

[阅读原文](https://arxiv.org/abs/2601.17593)

## 内容

arXiv:2601.17593v4 Announce Type: replace
Abstract: Large language models often externalize reasoning as linear chains, but many reasoning problems can be more naturally modeled as directed acyclic graphs (DAGs), where intermediate conclusions branch, merge, and are reused. Whether such graph structure is reflected in model internals remains unclear. We introduce Reasoning DAG Probing to answer this question. We formalize each premise, intermediate conclusion, and final answer as a DAG node, and train lightweight probes to predict node depth, pairwise distance, and adjacency from LLM hidden states. Across logical, mathematical, and code reasoning benchmarks, we find that DAG structure is meaningfully encoded in LLM representations: it peaks in intermediate layers, with later layers preferentially recover deeper nodes and longer-range reasoning dependencies, and becomes stronger with model scale. DAG structure also progressively emerges during autoregressive generation in ways that anticipate answer correctness, while steering activations toward the ground-truth DAG structure can convert some originally incorrect generations into correct ones. These results suggest that LLM reasoning is not purely sequential, but reflects measurable latent graph structure.
