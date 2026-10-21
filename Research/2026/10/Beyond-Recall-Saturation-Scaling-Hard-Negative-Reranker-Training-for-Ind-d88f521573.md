---
title: "Beyond Recall Saturation: Scaling Hard-Negative Reranker Training for Industrial Legal Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24478"
tags: ["难负例挖掘", "重排序", "法律检索"]
---

# Beyond Recall Saturation: Scaling Hard-Negative Reranker Training for Industrial Legal Retrieval

论文针对中文法律检索比较难负例策略，提出从嵌入挖掘到自挖掘的两阶段流程，训练后的 4B 重排序器在离线偏好评估中被偏好 72.4%。

[阅读原文](https://arxiv.org/abs/2610.24478)

## 内容

arXiv:2610.24478v1 Announce Type: new
Abstract: Industrial retrieval systems often improve quality by enlarging embedding candidate pools or adopting complex training pipelines. We show that, under a sufficiently large but practical candidate pool, embedding recall exhibits diminishing returns, motivating a closer examination of reranker quality. On Chinese legal retrieval benchmarks, embedding top-300 reaches a high-recall operating region, while relevant evidence may still be ranked below the output cutoff. We compare hard-negative strategies for reranker training, including embedding-mined, self-mined, and dynamic-negative variants, under aligned retrieval protocols that evaluate reranking after candidate retrieval. Among the evaluated staged configurations, an embedding-to-self-mined pipeline provides a favorable trade-off; additional dynamic stages do not improve all held-out metrics. The selected pipeline scales from a 0.6B to a 4B reranker. Relative to the native 4B reranker, the trained 4B Stage2 model improves reported metrics on the STARD and CSAID benchmarks and on an internal development set, and is preferred in 72.4\% of non-tied comparisons on 410 de-identified, reconstructed internal operational-query inputs in a latency-sensitive offline preference evaluation. These results support evaluating the retrieval and reranking stages separately when selecting an optimization target for industrial retrieval systems.
