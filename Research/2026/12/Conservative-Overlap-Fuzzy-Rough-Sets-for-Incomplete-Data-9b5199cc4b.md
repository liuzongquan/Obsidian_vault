---
title: "Conservative Overlap Fuzzy Rough Sets for Incomplete Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31329"
tags: ["模糊粗糙集", "缺失值", "属性约简"]
---

# Conservative Overlap Fuzzy Rough Sets for Incomplete Data

提出COFRS模型处理不完整数据，缺失值降低相似度，在11个UCI数据集上给出更紧凑约简。

[阅读原文](https://arxiv.org/abs/2611.31329)

## 内容

arXiv:2611.31329v2 Announce Type: replace
Abstract: Missing values break the equivalence classes on which rough set attribute reduction relies. The usual tolerance relation lets a missing value match any value, so objects with many missing values look alike. We propose the Conservative Overlap Fuzzy Rough Set (COFRS) model. Its similarity is the weighted overlap of the attributes present in both objects, divided by the fixed number of attributes |A|, so every missing value lowers the similarity. From this similarity we define a soft dependency degree on delta-granules and search for reducts by greedy backward elimination in O(|U|^2 |A|^2) time. We show that the relation is symmetric and not reflexive and that the dependency degree is not monotone, and we give a sufficient condition for monotonicity. On 11 incomplete UCI benchmarks the reduct size is set largely by the granule threshold. At equal size, the attributes chosen by COFRS give a higher kNN G-mean than random subsets and than the exact-match tolerance ranking, but not than the other rankings. COFRS returns smaller reducts than two of the three tolerance-based methods, with no significant difference in kNN accuracy, and it has the weakest results with an RBF-SVM. The gain is compactness, not predictive accuracy.
