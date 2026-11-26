---
title: "ChemDeduce: Benchmarking LLMs for Unknown Chemical Identification through Interactive Simulated Experiments"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33848"
tags: ["ChemDeduce", "化学识别", "交互实验"]
---

# ChemDeduce: Benchmarking LLMs for Unknown Chemical Identification through Interactive Simulated Experiments

提出ChemDeduce交互式评测框架，用带状态模拟实验室测试八款前沿LLM识别未知化学品，平均准确率仅23.83%至67.33%。

[阅读原文](https://arxiv.org/abs/2611.33848)

## 内容

arXiv:2611.33848v1 Announce Type: new
Abstract: Large language models (LLMs) have shown strong performance in chemical knowledge and reasoning, yet it remains unclear whether they can solve problems whose answers must be discovered through experimentation. We investigate this question through Unknown Chemical Identification, where a model must actively design experiments, interpret observations, update hypotheses, and ultimately identify a hidden substance. We introduce ChemDeduce, an interactive evaluation framework for assessing LLMs through simulated experiments. ChemDeduce formulates chemical identification as a sequential decision process and provides a stateful simulated laboratory with explicit instrument and operational constraints, enabling scalable and reproducible evaluation of iterative experimental reasoning. We benchmark eight frontier LLMs on 200 chemicals, yielding 1600 model--target pairs and 4800 episodes over three independent repetitions, and evaluate identification accuracy, operational compliance, interaction efficiency, and trajectory-level reasoning quality. Despite generating seemingly plausible experimental plans, current models achieve an average identification accuracy ranging from 23.83% to 67.33%, revealing substantial limitations in experiment selection, evidence interpretation, and sequential hypothesis refinement.
