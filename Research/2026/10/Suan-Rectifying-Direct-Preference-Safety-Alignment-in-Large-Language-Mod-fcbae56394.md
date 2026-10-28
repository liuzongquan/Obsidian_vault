---
title: "Suan: Rectifying Direct Preference Safety Alignment in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.08634"
tags: ["Suan", "偏好优化", "安全对齐"]
---

# Suan: Rectifying Direct Preference Safety Alignment in Large Language Models

提出梯度级偏好优化算法Suan，提升安全对齐的同时保持回复有用性、缓解过度拒答。

[阅读原文](https://arxiv.org/abs/2609.08634)

## 内容

arXiv:2609.08634v3 Announce Type: replace-cross
Abstract: Integrating robust safety guardrails into Large Language Models (LLMs) is essential for delivering helpful yet harmless responses. While proprietary systems exhibit reliable safety controls, their underlying methodologies and trade-offs remain largely undisclosed. Achieving comparable security in open-weight models remains a persistent challenge, as post-trained variants frequently suffer from over-refusal and degraded general quality. To overcome these drawbacks, we introduce Suan, a novel preference optimization algorithm. Unlike existing methods, we formulate the optimization objective directly at the gradient level, bypassing the standard variational derivation. As a result, we obtain more interpretable and robust training dynamics. Extensive evaluations across a diverse suite of competitive baselines and benchmarks demonstrate that Suan achieves superior safety alignment while fully preserving response utility.
