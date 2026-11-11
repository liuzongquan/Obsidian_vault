---
title: "Capacity Allocation at the Source: Sparse Target Optimization for LLM Knowledge Editing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12995"
tags: ["知识编辑", "稀疏目标优化", "ℓ1正则"]
---

# Capacity Allocation at the Source: Sparse Target Optimization for LLM Knowledge Editing

发现目标隐状态构造影响知识编辑干扰，提出ℓ1正则稀疏目标优化，减少编辑对其它知识的影响。

[阅读原文](https://arxiv.org/abs/2611.12995)

## 内容

arXiv:2611.12995v1 Announce Type: new
Abstract: Knowledge editing has emerged as a promising approach for efficiently updating embedded knowledge in large language models (LLMs). It first computes an ideal target hidden state that steers the LLM toward the new output, and then edits the model parameters so that the original hidden state is mapped to this target. While most existing methods focus on the second stage of parameter editing in preserving other knowledge, we find that the upstream construction of the target hidden state also plays an important role in allocating the model's limited capacity space. We first establish a theoretical connection between interference in the parameter space and interference between target hidden states, showing that the two are positively correlated. Building on this insight, we propose a simple yet effective $\ell\_1$ regularization method that prunes away unnecessary ``tentacles'' of each knowledge vector, retaining only the essential components. With fewer extraneous tentacles, each edit affects less other knowledge, enabling better coexistence. Extensive experiments across multiple LLMs and benchmark datasets verify the effectiveness of our method. Code: https://github.com/wintersdragon-c/STO.
