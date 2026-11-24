---
title: "When do stored facts become available in looped transformers?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28808"
tags: ["循环架构", "事实召回", "机制分析"]
---

# When do stored facts become available in looped transformers?

论文研究循环Transformer中存储事实何时可读取，通过逐层读出与因果干预揭示检索的训练相关时间表。

[阅读原文](https://arxiv.org/abs/2611.28808)

## 内容

arXiv:2611.28808v1 Announce Type: new
Abstract: Looped transformers do not acquire new knowledge during a forward pass. Prior work shows that they store as many bits in their weights as non-looped models. It remains unclear how recurrence makes this knowledge available during inference. We study this question using synthetic factual recall and multi-hop reasoning, measuring depth-resolved readable information in bits with native readouts and tuned lenses. Under final-loop supervision, single-hop facts become readable progressively: heavier memorization loads delay retrieval despite comparable final readable information. Untied baselines of equal unrolled depth concentrate retrieval near the end of their stacks, whereas looped models expose facts earlier. This delay is not intrinsic to the tested recall tasks: training with supervision and depth-specific readouts at every loop makes near-final information readable after the first loop in all tested configurations. Representational analysis shows value-related structure emerging within states organized by the query key. We then study multi-hop chains whose facts are stored in the weights rather than given in the prompt. Intermediate entities become decodable in chain order, and aligned transitions show next-entity structure developing while current-entity structure remains dominant. Interventions in a released six-recurrence model establish a causal role for these representations. Counterfactual replacements of a probe-defined entity component at a single prompt position redirect downstream bridge entities and the final answer. Conversely, replacements from queries that reach the same entity through different preceding relations, preserving the remaining relation suffix, retain the original answer in over 99.5\% of tested cases. These results distinguish a training-dependent schedule for factual recall from the causal role of retrieved-entity representations in subsequent composition.
