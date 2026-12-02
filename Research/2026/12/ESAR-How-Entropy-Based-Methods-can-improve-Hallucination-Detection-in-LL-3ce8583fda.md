---
title: "ESAR: How Entropy-Based Methods can improve Hallucination Detection in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01308"
tags: ["ESAR", "熵方法", "幻觉检测"]
---

# ESAR: How Entropy-Based Methods can improve Hallucination Detection in LLMs

分析token概率与熵用于LLM幻觉检测，提出单轮TESAR与多轮ESAR，并指出各方法性能高度依赖场景。

[阅读原文](https://arxiv.org/abs/2612.01308)

## 内容

arXiv:2612.01308v1 Announce Type: new
Abstract: Despite their strong performance across a wide range of tasks, Large Language Models (LLMs) are prone to hallucinations, i.e., plausible-sounding but incorrect outputs. Uncertainty Quantification aims to detect hallucinations by estimating the model's uncertainty in its generation. There exists a variety of methods in uncertainty quantification for LLMs, ranging from methods that require only a single generation to multi-round scores that examine variety over multiple outputs. Many methods are based on either the log-probabilities or the entropy values of the generated probability distributions for each token position. A mathematical analysis of these quantities shows the advantages of entropy methods. We therefore propose the entropy-based single-round score TESAR and its multi-round extension ESAR. We compare our methods with state-of-the-art uncertainty scores and demonstrate that the performance of the considered methods is highly scenario-specific.
