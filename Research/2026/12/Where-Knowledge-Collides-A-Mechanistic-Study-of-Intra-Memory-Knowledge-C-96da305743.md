---
title: "Where Knowledge Collides: A Mechanistic Study of Intra-Memory Knowledge Conflict in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.09445"
tags: ["知识冲突", "注意力头", "机制可解释"]
---

# Where Knowledge Collides: A Mechanistic Study of Intra-Memory Knowledge Conflict in Language Models

机制分析模型内部知识冲突，发现冲突多在末层产生，注意力头干预比层级干预更有效。

[阅读原文](https://arxiv.org/abs/2601.09445)

## 内容

arXiv:2601.09445v3 Announce Type: replace-cross
Abstract: In language models (LMs), intra-memory knowledge conflict arises when inconsistent information about the same subject is encoded within the model's parametric knowledge. Prior work has primarily focused on resolving conflicts between a model's internal knowledge and external sources, which is known as context-memory knowledge conflict, through approaches such as fine-tuning or knowledge editing, while the understanding of conflicts that arise internally remains largely unexplored. In this work, we design a framework to identify where internal conflicting knowledge is encoded within LMs. We test our framework on four LMs using both synthetic and real-world knowledge conflicts. We find that internal conflicts often arise and are resolved in the final layers across all models, but that interventions are markedly less effective on real-world knowledge conflicts. Targeted attention-head interventions outperform layer-wise ones, and a filtering analysis shows that heads specialized for a single competing fact are far more common in synthetic conflicts, helping explain this gap. Finally, we find no evidence of a single universal circuit for handling knowledge conflict. Instead, our results suggest that distinct circuits may separately encode competing pieces of knowledge, giving rise to conflict. Our results offer a first mechanistic account of intra-memory conflict resolution and highlight a substantial gap between synthetic and real-world settings.
