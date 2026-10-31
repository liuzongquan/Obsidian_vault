---
title: "From Error Prediction to Causal Influence: Auditing SAE Features in Multiple-Choice QA"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38067"
tags: ["稀疏自编码器", "因果干预", "Gemma Scope"]
---

# From Error Prediction to Causal Influence: Auditing SAE Features in Multiple-Choice QA

在Gemma 3上过滤格式污染特征后做因果干预，发现SAE特征只反映依赖上下文的答案竞争而非错误机制。

[阅读原文](https://arxiv.org/abs/2610.38067)

## 内容

arXiv:2610.38067v1 Announce Type: cross
Abstract: Sparse autoencoders (SAEs) can predict internal features associated with model errors, but association alone does not establish causal influence. We study this distinction in multiple-choice question answering, where answer preference can be measured by the logit margin between the correct answer and the competing choices. Across eight datasets, we analyze Gemma~3 1B and 4B with Gemma Scope SAEs. We propose a pipeline to filter out the features that have high correlation with format and content artifacts, such as prompt and answer permutation, and evaluate the remaining ones with causal feature interventions. Our results show that SAE activations contain predictive signals about wrongness and uncertainty across models and datasets. After filtering artifact-contaminated features, selected features for causal intervention at question and option spans produce larger absolute margin shifts and a higher wrong-to-correct rate than randomly selected features, indicating greater causal leverage. However, answer flips are rare, and we do not observe stable effect directions across meaning-preserving changes in prompt format and answer order. An adapted HalluSAE baseline produces larger final-token margin changes, but relies on substantially contaminated features and does not significantly improve correction rates. Therefore, the identified features reflect context-dependent answer competition rather than the mechanism of incorrect answer errors.
