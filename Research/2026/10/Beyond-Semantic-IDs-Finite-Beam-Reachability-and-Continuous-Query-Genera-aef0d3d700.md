---
title: "Beyond Semantic IDs: Finite-Beam Reachability and Continuous-Query Generation in Generative Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12977"
tags: ["语义ID", "生成式推荐", "连续查询"]
---

# Beyond Semantic IDs: Finite-Beam Reachability and Continuous-Query Generation in Generative Recommendation

分析有限束解码下语义ID的到达性约束，提出连续查询范式CQG-Single与CQG-AR，前者在七次运行中全面超越TIGER风格基线且可训练参数仅为其55.3%。

[阅读原文](https://arxiv.org/abs/2610.12977)

## 内容

arXiv:2610.12977v1 Announce Type: new
Abstract: Generative recommendation (GR) of social media platforms commonly retrieves items by autoregressively decoding discrete Semantic IDs (SIDs) with finite-width beam search. This work examines how this output interface constrains whether held-out targets enter finite returned lists, while distinguishing catalog-wide scoreability from empirical top-K support. We introduce two continuous-query paradigms: CQG-Single generates one retrieval query in a single pass, and CQG-AR autoregressively generates continuous residual updates, retaining step-wise decoding while removing the SID item-token vocabulary, code lookup, and discrete beam expansion. These designs thereby eliminate the SID-specific reachability constraint induced by finite-beam decoding and avoid the technical challenge of aligning a discrete SID vocabulary with the pretrained backbone's vector space. Both methods make every encoded item directly scoreable through dense or approximate-nearest-neighbor retrieval. Under a unified protocol with valid-prefix constrained decoding, CQG-Single exceeds the TIGER-style baseline in all seven runs while using 55.3% as many trainable parameters. CQG-AR remains comparable on ML-1M and is numerically stronger on Beauty and Sports datasets. A controlled depth ablation further shows that additional continuous refinement does not monotonically improve shallow accuracy. These findings motivate decoupling output representation, autoregressive modeling, and retrieval budget when evaluating generative recommendation systems.
