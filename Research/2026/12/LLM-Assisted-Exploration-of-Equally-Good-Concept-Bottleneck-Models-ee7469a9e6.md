---
title: "LLM-Assisted Exploration of Equally Good Concept Bottleneck Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 69
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03059"
tags: ["PluralCBM", "概念瓶颈", "可解释性"]
---

# LLM-Assisted Exploration of Equally Good Concept Bottleneck Models

PluralCBM用多样性正则联合训练，在LLM生成概念空间中发现多个准确率相近但语义不同的模型。

[阅读原文](https://arxiv.org/abs/2612.03059)

## 内容

arXiv:2612.03059v1 Announce Type: new
Abstract: Interpretability is essential for high-stakes scenarios as it allows users to verify models' decision making process. Concept bottleneck models (CBMs) provide such interpretability by making predictions from intermediate, human-understandable concepts. Recent methods use large language models (LLMs) to automatically construct concept vocabularies and build CBMs with scalability and transparency. However, they typically produce a single model through a deterministic pipeline, overlooking the diversity and complementary information available within large concept spaces. In this work, we introduce PluralCBM, a diversity-regularized joint-training framework for discovering semantically distinct yet comparably accurate CBMs within LLM-generated concept spaces. We evaluate the coverage and validity of the resulting concept spaces across two text classification tasks. Empirically, our method exhibits more semantically distinct decision-making rationales than existing baselines across four practical high-stakes tasks in medicine, finance, and content safety, allowing users to audit and steer model behavior.
