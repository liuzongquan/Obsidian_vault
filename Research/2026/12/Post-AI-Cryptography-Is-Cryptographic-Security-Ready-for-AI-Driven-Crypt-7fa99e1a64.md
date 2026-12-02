---
title: "Post-AI Cryptography: Is Cryptographic Security Ready for AI-Driven Cryptanalysis?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00760"
tags: ["后AI密码学", "密码分析", "发现差距"]
---

# Post-AI Cryptography: Is Cryptographic Security Ready for AI-Driven Cryptanalysis?

提出后AI密码学范式，讨论AI加速密码分析下的安全参数与发现差距。

[阅读原文](https://arxiv.org/abs/2612.00760)

## 内容

arXiv:2612.00760v1 Announce Type: cross
Abstract: Advances in artificial intelligence affect both the cost of cryptanalytic attacks and the process of discovering them. In 2026, research with frontier language models led to the withdrawal of a lattice signature candidate from the NIST process, improved an attack on seven-round AES-128, and produced quasi-polynomial quantum algorithms for small-rank module lattices over power-of-two cyclotomic rings. None of them threatens a deployed standard, yet together they show that security parameters are calibrated against the best known attacks while the rate at which better attacks are found is no longer constant. We propose Post-AI Cryptography, a research paradigm for the design, evaluation, and lifecycle management of cryptographic systems under adversaries that use AI to discover, optimize, and operationalize cryptanalytic methods, built around three concepts. The cryptanalytic discovery gap, measured in bits, separates the best known attack from the best possible one; certifying a bound on it that implies superpolynomial key-recovery hardness would separate P from NP. The confidence premium, a difference of probabilities, is the protection owed only to attacks not yet found; any discovery mechanism that is complete in the limit erodes it, while residual risk stays capped by the defender's uncertainty about true hardness. The discovery-aware security level states in bits what holds over a protection horizon when AI may speed up discovery, enlarge individual improvements, or open new lines of attack, with tail bounds and a sensitivity analysis based on historical jumps. We also formalize an AI-augmented adversary, derive five design principles, and outline a research agenda.
