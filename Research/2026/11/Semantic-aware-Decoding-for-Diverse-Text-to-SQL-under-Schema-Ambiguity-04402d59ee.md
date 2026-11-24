---
title: "Semantic-aware Decoding for Diverse Text-to-SQL under Schema Ambiguity"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30873"
tags: ["Text-to-SQL", "Schema歧义", "Logit调整"]
---

# Semantic-aware Decoding for Diverse Text-to-SQL under Schema Ambiguity

提出免训练的语义感知logit调整解码，提升歧义schema下SQL解释多样性。

[阅读原文](https://arxiv.org/abs/2611.30873)

## 内容

arXiv:2611.30873v1 Announce Type: cross
Abstract: Real-world text-to-SQL systems often face schema ambiguity, where a question can map to multiple plausible schema elements. To support downstream disambiguation, SQL generation systems should include diverse interpretations among their top-k predictions. However, large language models (LLMs) typically favor a single interpretation, producing highly skewed outputs. We propose Semantic-aware Logit Adjustment (SLA), a training-free decoding method that promotes diverse SQL generation by adjusting token logits based on semantic similarity between schema elements. Unlike prior approaches that rely on reasoning-intensive prompting or task-specific fine-tuning, SLA is efficient, model-agnostic, and easy to deploy. Experiments show that SLA consistently improves interpretation coverage over standard decoding and remains competitive with existing diversity-oriented methods at substantially lower inference cost.
