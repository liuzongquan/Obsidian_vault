---
title: "Markovian Generation Chains in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.11228"
tags: ["生成链", "马尔可夫链", "迭代改写"]
---

# Markovian Generation Chains in Large Language Models

把LLM反复改写与回译建模为马尔可夫生成链，分析温度与初始句如何影响输出多样性。

[阅读原文](https://arxiv.org/abs/2603.11228)

## 内容

arXiv:2603.11228v2 Announce Type: replace-cross
Abstract: The widespread use of large language models (LLMs) raises an important question: how do texts evolve when they are repeatedly processed by LLMs? In this paper, we define this iterative inference process as Markovian generation chains, where each step takes a specific prompt template and the previous output as input, without including any prior data. In iterative rephrasing and round-trip translation experiments, the output either converges to a small recurrent set or continues to produce novel sentences within a finite horizon. Through sentence-level Markov chain modeling and analysis of simulated data, we show that iterative process can either increase or reduce the diversity depending on factors such as the temperature parameter and the initial input sentence. These results offer valuable insights into the dynamics of iterative LLM inference and their implications for multi-agent LLM systems.
