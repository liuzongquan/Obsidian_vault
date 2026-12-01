---
title: "ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact-Checking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.13842"
tags: ["ADMIT", "RAG投毒", "事实核查"]
---

# ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact-Checking

提出ADMIT，仅注入少量文档即可误导RAG事实核查，且可跨模型迁移。

[阅读原文](https://arxiv.org/abs/2510.13842)

## 内容

arXiv:2510.13842v3 Announce Type: replace-cross
Abstract: Knowledge poisoning injects misleading content into the knowledge base of a Retrieval-Augmented Generation (RAG) system to manipulate its outputs. Prior work often assumes that poisoned passages fill the entire retrieved context. In real-world fact-checking, however, credible evidence is also retrieved, and knowledge sources dominated by misinformation would be considered unreliable. Therefore, we propose ADMIT (ADversarial Multi-Injection Technique), a black-box attack on RAG-based fact-checking that injects only a few passages into the knowledge base, a setting we call few-shot knowledge poisoning. We find that ADMIT-generated misinformation can mislead fact-checkers into producing and justifying incorrect verdicts, even in the presence of credible evidence. Such misinformation is also stylistically similar to the evidence observed by the attacker. Extensive experiments on four fact-checking benchmarks show that ADMIT is effective across domains, transfers across LLMs and retrievers, and remains effective against existing defenses. Our code is available at https://github.com/wuyoscar/ADMIT.
