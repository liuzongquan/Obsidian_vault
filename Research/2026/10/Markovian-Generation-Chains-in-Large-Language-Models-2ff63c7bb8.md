---
title: "Markovian Generation Chains in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.11228"
tags: ["马尔可夫生成链", "迭代改写", "文本多样性"]
---

# Markovian Generation Chains in Large Language Models

定义马尔可夫生成链，用迭代改写与往返翻译实验分析LLM反复处理文本的收敛与多样性变化。

[阅读原文](https://arxiv.org/abs/2603.11228)

## 内容

arXiv:2603.11228v2 Announce Type: replace
Abstract: The widespread use of large language models (LLMs) raises an important question: how do texts evolve when they are repeatedly processed by LLMs? In this paper, we define this iterative inference process as Markovian generation chains, where each step takes a specific prompt template and the previous output as input, without including any prior data. In iterative rephrasing and round-trip translation experiments, the output either converges to a small recurrent set or continues to produce novel sentences within a finite horizon. Through sentence-level Markov chain modeling and analysis of simulated data, we show that iterative process can either increase or reduce the diversity depending on factors such as the temperature parameter and the initial input sentence. These results offer valuable insights into the dynamics of iterative LLM inference and their implications for multi-agent LLM systems.
