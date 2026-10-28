---
title: "PubMedCausal: A Span-Level Annotated Corpus for Causal Relation Extraction in Biomedical Text"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.28363"
tags: ["PubMedCausal", "因果关系抽取", "生物医学"]
---

# PubMedCausal: A Span-Level Annotated Corpus for Causal Relation Extraction in Biomedical Text

发布PubMedCausal跨度级生物医学因果语料含6491个因果对，PubMedBERT检测F1 0.7391，DeepSeek-R1-32B抽取最佳。

[阅读原文](https://arxiv.org/abs/2605.28363)

## 内容

arXiv:2605.28363v2 Announce Type: replace
Abstract: Causal relation extraction (CRE) is central to biomedical text mining, but current resources often conflate causal relations with broader associations, restrict annotation to sentence-level examples, or focus mainly on explicit causal cues. This limits their usefulness for evaluating whether models can recover causal claims as they are actually expressed in biomedical text. We introduce PubMedCausal, a span-level annotated corpus for biomedical CRE built from PubMed abstracts. The corpus contains 30,000 paragraph-level rows, including 3,945 causal rows and 6,491 adjudicated cause--effect pairs. Each causal relation is annotated with full-text cause and effect spans, causality type, and sententiality, enabling evaluation of both causal detection and full-span causal extraction. We benchmark discriminative encoders and open-source generative models across detection and extraction settings. For causal detection, biomedical encoders are strongest, with PubMedBERT reaching an F$\_1$ score of 0.7391. For span-level extraction, the best generative baseline is DeepSeek-R1-32B with few-shot prompting, reaching a Cosine Pair F$\_1$ of 0.6765. We further test transfer learning by evaluating PubMedCausal-trained encoders on external causal relation datasets, showing that the resource supports cross-dataset evaluation. Our results show that biomedical CRE remains difficult under class imbalance, long causal spans, implicit causality, inter-sentential relations, and prompt sensitivity. Code and Data can be found here: https://github.com/josiahpaul07/PubMedCausal\_Exp
