---
title: "ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact-Checking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.13842"
tags: ["RAG投毒", "少样本攻击", "事实核查"]
---

# ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact-Checking

提出少样本知识投毒攻击ADMIT，可在存在可信证据时误导RAG事实核查系统。

[阅读原文](https://arxiv.org/abs/2510.13842)

## 内容

arXiv:2510.13842v4 Announce Type: replace-cross
Abstract: Knowledge poisoning injects malicious content into the knowledge base of a Retrieval-Augmented Generation (RAG) system to manipulate its outputs. Prior work often assumes that poisoned passages dominate the retrieved context. In real-world fact-checking, however, systems draw on reliable knowledge sources and are expected to justify their verdicts. To examine whether such systems remain vulnerable under these conditions, we propose ADMIT (ADversarial Multi-Injection Technique), a black-box attack that injects only a few passages into the knowledge base, a setting we call few-shot knowledge poisoning. ADMIT-generated misinformation can mislead fact-checkers even in the presence of credible evidence, with incorrect verdicts also appearing in their justifications. Such misinformation is also textually similar to clean evidence. Extensive experiments on four fact-checking benchmarks show that ADMIT is effective across domains, transfers across LLMs, achieves high recall across retrievers, and remains effective against existing defenses. Our code is available at https://github.com/wuyoscar/ADMIT.
