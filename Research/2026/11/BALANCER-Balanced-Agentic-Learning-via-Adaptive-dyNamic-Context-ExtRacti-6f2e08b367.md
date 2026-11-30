---
title: "BALANCER: Balanced Agentic Learning via Adaptive dyNamic Context ExtRaction for Hard Word Sense Disambiguation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36259"
tags: ["BALANCER", "词义消歧", "Agent"]
---

# BALANCER: Balanced Agentic Learning via Adaptive dyNamic Context ExtRaction for Hard Word Sense Disambiguation

提出Agent式动态检索外部知识的流程，平衡各词义考量，在稀有与困难词义基准上达最优并发布HardMWSD。

[阅读原文](https://arxiv.org/abs/2611.36259)

## 内容

arXiv:2611.36259v1 Announce Type: new
Abstract: Large Language Models (LLMs), trained on trillions of tokens, demonstrate strong capabilities in capturing common lexical semantics. However, these models still struggle with less frequent homonyms, which are underrepresented in training data and receive limited attention during inference. As a result, misinterpretations of such senses can propagate substantial downstream errors, especially in domain-specific contexts. We propose an Agentic LLM-driven pipeline that dynamically retrieves and integrates external knowledge to enhance sense interpretation. The proposed framework promotes balanced consideration of all possible word senses during the reasoning process, enabling more accurate identification of the intended meaning in context. We benchmark our approach against two-step fine-tuned, low-parameter LLM baselines and show that enforcing balanced sense representation significantly improves Word Sense Disambiguation (WSD) performance. Our method achieves state-of-the-art performance on rare and hard senses (HardEN & 42D) benchmarks. In addition, we introduce HardMWSD, a curated subset of XLWSD designed to stress-test edge cases across languages. Experimental results confirm that the proposed Agentic approach generalizes effectively in multilingual settings, establishing a robust and scalable solution for fine-grained sense disambiguation.
