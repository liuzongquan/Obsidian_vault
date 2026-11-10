---
title: "Geometric Latent Reasoning Induces Shorter Generations in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.02248"
tags: ["GLR", "潜在推理", "短生成"]
---

# Geometric Latent Reasoning Induces Shorter Generations in LLMs

提出几何潜在推理GLR，在嵌入空间预测方向更新，在Qwen3数学推理上诱导更短生成且常以更少步骤答对。

[阅读原文](https://arxiv.org/abs/2606.02248)

## 内容

arXiv:2606.02248v2 Announce Type: replace
Abstract: Large language models solve complex problems by generating lengthy chains of explicit reasoning tokens. While effective, this makes reasoning expensive, length-sensitive, and constrained to (discrete) natural language. While latent reasoning offers a continuous alternative, determining useful structures for intermediate latent states is an open challenge. In this paper, we formulate latent reasoning as a geometric path-approximation problem within the model's pretrained token-embedding space. We introduce Geometric Latent Reasoning (GLR), which uses a lightweight transition head to predict iterative direction updates in embedding space. Using textual chain-of-thought traces as anchors, GLR learns to approximate discrete reasoning trajectories while permitting continuous deviations from exact token embeddings. Evaluations on mathematical reasoning benchmarks using Qwen3 models reveal an emergent phenomenon: geometric latent reasoning induces substantially shorter generations without an explicit length objective. By replacing early explicit reasoning with continuous latent steps, models often reach correct answers using substantially fewer total generation steps. These findings suggest that continuous trajectories act as compact intermediate reasoning states, exposing a new tradeoff between latent computation budget, output length, and accuracy. Our code is publicly available at: https://github.com/idiap/GLR. The project page is available at: https://glr-llm.github.io/.
