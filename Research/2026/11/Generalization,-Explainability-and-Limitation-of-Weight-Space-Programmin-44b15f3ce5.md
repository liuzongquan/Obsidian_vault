---
title: "Generalization, Explainability and Limitation of Weight-Space Programming"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37841"
tags: ["WEBench", "权重空间编程", "GPT-6.2"]
---

# Generalization, Explainability and Limitation of Weight-Space Programming

发布WEBench共210个任务考察LLM权重空间编程，GPT-6-Astra通过83%，失败多集中在依赖真实数据的任务。

[阅读原文](https://arxiv.org/abs/2611.37841)

## 内容

arXiv:2611.37841v1 Announce Type: cross
Abstract: The surprising ability of large language models (LLMs) to work directly on the weights of neural networks, known as weight-space programming, may be a genuine capability, or a limited one that is largely explained by their familiarity with widely used architectures. The evidence so far comes from few experiments on such architectures, and how far the ability generalizes to new networks and tasks remains unclear. We introduce the Weight Engineering Benchmark (WEBench), with 210 tasks in 56 families that cover 10 categories of operations for creating, modifying and analyzing networks. We deliberately focused on small networks so that failures cannot be attributed to scale. Each task family is hardened by varying one design factor at a time, to find where its pass rate declines. Every task has at least 3 instances, in many cases on different networks. We evaluated GPT-6-Astra (Astra) once on each instance in an agentic setup, with up to 90 replies and at most 50 runs of a network. Astra passed 1,218 of 1,461 scored instances (83%). It generalized to networks with rare sine or triangle-wave units and to sequences of a million steps, and it passed all 448 instances in which the weights alone determine the answer. Many of its successes can be explained by techniques that a human can follow and check, such as the Chinese remainder theorem, covariances solved from stored statistics, and exact proofs. Its generalization nevertheless has a clear limit. Astra failed in all 10 categories, and 8 of them contain tasks on which it failed the majority of the instances. Almost all of its failures arise where the weights were learned and the answer depends on real data that it cannot see. In the failures that we analyzed, it had acted on a wrong assumption without a check that could expose it. Task statements, weights and records of all attempts are at https://github.com/StanfordBioinformatics/WEBench.
