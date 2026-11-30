---
title: "Clustering-Based Stateful Defences Won't Prevent Iterative Jailbreaking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35163"
tags: ["越狱分类器", "有状态防御", "BPJ"]
---

# Clustering-Based Stateful Defences Won't Prevent Iterative Jailbreaking

研究基于聚类的有状态越狱分类器，可将BPJ成功率从77%降至0%，但新攻击可达100%。

[阅读原文](https://arxiv.org/abs/2611.35163)

## 内容

arXiv:2611.35163v1 Announce Type: cross
Abstract: AI model providers use classifiers to block jailbreak attempts. Such classifiers are typically stateless, judging a single query at a time, and have been shown to be vulnerable to attacks that develop a jailbreak by iterating against the classifier. Here, we study clustering-based stateful classifiers, which judge groups of similar queries. We show that stateful classifiers are more robust to leading iterative jailbreak attacks, reducing the attack success rate (ASR) of Boundary Point Jailbreaking (BPJ) from 77% to 0% and of Prompt Automatic Iterative Refinement (PAIR) from 80% to 9%. We then introduce three attacks that target different goals of stateful defences and show that these attacks reach up to 100% ASR against implementations of stateful classifiers. Our results suggest that stateful classifiers are a promising approach to defend against iterative jailbreaking, but that attackers can adapt to target them.
