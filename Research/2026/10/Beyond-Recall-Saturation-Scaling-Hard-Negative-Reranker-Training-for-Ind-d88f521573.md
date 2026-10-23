---
title: "Beyond Recall Saturation: Scaling Hard-Negative Reranker Training for Industrial Legal Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24478"
tags: ["重排器", "硬负样本", "法律检索"]
---

# Beyond Recall Saturation: Scaling Hard-Negative Reranker Training for Industrial Legal Retrieval

论文研究法律检索重排器训练，发现嵌入召回饱和后，嵌入到自采样硬负样本流程收益最优。

[阅读原文](https://arxiv.org/abs/2610.24478)

## 内容

arXiv:2610.24478v2 Announce Type: replace
Abstract: Industrial retrieval systems often improve quality by enlarging embedding candidate pools or adopting complex training pipelines. We show that, under a sufficiently large but practical candidate pool, embedding recall exhibits diminishing returns, motivating a closer examination of reranker quality. On Chinese legal retrieval benchmarks, embedding top-300 reaches a high-recall operating region, while relevant evidence may still be ranked below the output cutoff. We compare hard-negative strategies for reranker training, including embedding-mined, self-mined, and dynamic-negative variants, under aligned retrieval protocols that evaluate reranking after candidate retrieval. Among the evaluated staged configurations, an embedding-to-self-mined pipeline provides a favorable trade-off; additional dynamic stages do not improve all held-out metrics. The selected pipeline scales from a 0.6B to a 4B reranker. Relative to the native 4B reranker, the trained 4B Stage2 model improves reported metrics on the STARD and CSAID benchmarks and on an internal development set, and is preferred in 72.4\% of non-tied comparisons on 410 de-identified, reconstructed internal operational-query inputs in a latency-sensitive offline preference evaluation. These results support evaluating the retrieval and reranking stages separately when selecting an optimization target for industrial retrieval systems.
