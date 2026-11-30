---
title: "Conf-Guard: Dynamic Multi-Turn Jailbreak Detection with Conformal Guarantees"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35088"
tags: ["Conf-Guard", "越狱检测", "保形预测"]
---

# Conf-Guard: Dynamic Multi-Turn Jailbreak Detection with Conformal Guarantees

提出Conf-Guard，用动态分数和保形阈值检测多轮越狱，提供攻击拦截比例保证。

[阅读原文](https://arxiv.org/abs/2611.35088)

## 内容

arXiv:2611.35088v1 Announce Type: cross
Abstract: As the applications of large language models (LLMs) expand to critical domains, their capacity for abstention becomes increasingly vital. Current methods treat abstention mostly as a single-turn problem, rather than a conversational one. This issue is of particular importance for securing LLMs against adversarial threats, which have recently shifted from single-turn attacks to sophisticated conversational exploits where malicious intent gradually unfolds across multiple turns. Traditional defences struggle to guard against multi-turn attacks and do not offer formal guarantees on the percentage of attacks they block. Here, we propose Conf-Guard, a novel framework that operates by keeping track of a scalar score which dynamically evolves throughout the conversation, and by terminating the conversation if the score breaches a threshold. We show that the threshold can be selected so as to achieve a distribution-free conformal guarantee, which, for jailbreak detection, formally ensures a user-specified percentage of attacks is successfully blocked. We also propose specific choices of score functions obtained by combining leading pre-trained jailbreak detection classifiers with an outlier detection metric. Through extensive empirical experiments, we show that Conf-Guard achieves its conformal guarantee and that our proposed score functions result in improved false refusal rates over their underlying classifiers. Our code is available at https://github.com/layer6ai-labs/conf\_guard. Warning: the data we use in this paper contains jailbreak attacks with toxic and offensive language.
