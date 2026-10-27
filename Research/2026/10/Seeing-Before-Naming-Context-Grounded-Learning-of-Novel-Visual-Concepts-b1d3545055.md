---
title: "Seeing Before Naming: Context-Grounded Learning of Novel Visual Concepts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.34846"
tags: ["SynerNet", "新概念学习", "语义锚点"]
---

# Seeing Before Naming: Context-Grounded Learning of Novel Visual Concepts

提出上下文锚定的新视觉概念学习方法SynerNet，16-shot平均准确率74.35%。

[阅读原文](https://arxiv.org/abs/2610.34846)

## 内容

arXiv:2610.34846v1 Announce Type: new
Abstract: Learning an unfamiliar visual category requires more than adapting a classifier: the model must connect its visual evidence to a useful semantic name. A pre-trained vision-language model can retain discriminative image features while providing a weak textual anchor for the target concept. We address this imbalance through context-grounded semantic anchoring. Our framework, SynerNet, learns concept-specific name embeddings, exposes them to compatible linguistic contexts, and conditions their representations on visual evidence. Difficulty-aware processing and adaptive objective weighting coordinate this adaptation while retaining the pre-trained backbone. On four VISTA-Beyond domains, SynerNet reaches a mean 16-shot accuracy of 74.35%, compared with 72.45% for few-shot name learning. Across 14 domains in the name-masked transfer setting, it improves mean accuracy from 45.17% to 46.74%. Ablations identify concept-specific name embeddings and cross-modal context integration as important components. These results support treating concept acquisition as the construction of visually grounded semantic anchors.
