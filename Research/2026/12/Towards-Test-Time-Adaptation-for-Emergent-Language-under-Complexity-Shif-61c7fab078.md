---
title: "Towards Test-Time Adaptation for Emergent Language under Complexity Shifts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37985"
tags: ["涌现语言", "测试时适应", "指称游戏"]
---

# Towards Test-Time Adaptation for Emergent Language under Complexity Shifts

提出发送方测试时适应框架，使涌现语言在更复杂指称场景下提升通信准确率。

[阅读原文](https://arxiv.org/abs/2611.37985)

## 内容

arXiv:2611.37985v1 Announce Type: cross
Abstract: Emergent communication research has achieved high coordination in referential games, inducing discrete protocols that resemble language-like symbol systems. Despite extensive work across diverse emergent-language settings, a key gap remains: what happens when test instances demand finer distinctions or far more confusable distractors than in training? In emergent-language setups, however, the sender policy is fixed after training, leaving it unable to produce a more informative message when test instances become more complex, despite the expectation we place on the flexibility and adaptability of language. To address this deployment-time mismatch, we introduce a sender-side test-time adaptation framework that optimizes message generation using only the sender's internal self-play objective. While this concept represents a general framework, we specifically instantiate and evaluate it using a Vector-Quantized Emergent Language (VQ-EL) architecture, enabling variable-length descriptions using inference-time optimization without extra interaction rounds. Our experiments demonstrate that, across more complex inputs and more challenging candidate sets, our method consistently improves communication accuracy and, when needed, benefits from more descriptive messages. Our findings position test-time adaptation as a practical mechanism for making emergent languages robust to increased deployment-time complexity, offering a novel approach to adapting agents for real-world referential settings where the required message specificity is unpredictable. Code is available at: https://github.com/MehdiJmlkh/Test-Time-Emergent-Language.
