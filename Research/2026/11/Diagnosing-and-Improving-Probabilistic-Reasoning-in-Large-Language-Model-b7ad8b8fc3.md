---
title: "Diagnosing and Improving Probabilistic Reasoning in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38005"
tags: ["概率推理", "决策理论", "RL干预"]
---

# Diagnosing and Improving Probabilistic Reasoning in Large Language Models

提出决策理论框架分解LLM概率推理损失，并评估针对信念、决策或二者的RL干预及其迁移效果。

[阅读原文](https://arxiv.org/abs/2609.38005)

## 内容

arXiv:2609.38005v4 Announce Type: replace
Abstract: Large language models (LLMs) are increasingly proposed as decision assistants who must reason probabilistically from available evidence under explicit decision costs. We propose a decision-theoretic framework that decomposes LLMs' decision loss into two components: forming accurate beliefs from provided evidence and translating those beliefs into actions that optimize a provided utility function. Using a synthetic benchmark with known ground truth, we apply the decomposition to characterize probabilistic reasoning in frontier and open-sourced models. We further evaluate whether RL interventions targeting beliefs, decisions, or both improve these components across three domains, whether improvements transfer across components and elicitation formats, and whether decision performance can improve without improvement in belief formation. We find that targeting one component of probabilistic reasoning improves the target without necessarily transferring to others, and that jointly targeting belief formation and decision-making improves both but hinges on matched formats between training and evaluation.
