---
title: "Meddies-PII: A Multilingual Framework for Personally Identifiable Information Extraction in Clinical De-identification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29491"
tags: ["Meddies-PII", "临床去标识", "350M分类器"]
---

# Meddies-PII: A Multilingual Framework for Personally Identifiable Information Extraction in Clinical De-identification

发布覆盖17种语言的临床PII数据集，350M分类器在15个公开基准均值F1达0.827。

[阅读原文](https://arxiv.org/abs/2611.29491)

## 内容

arXiv:2611.29491v1 Announce Type: new
Abstract: Multilingual PII extraction in clinical text is limited by scarce governed data and by synthetic corpora whose construction is thinly documented. We present a large multilingual dataset covering seventeen languages, including seven Southeast Asian languages, and nine PII labels. We also document a detailed generation pipeline and release the complete prompts, catalogues, checks and label maps. A compact 350M-parameter BIOES token classifier trained on the resource achieves the highest score on all fifteen public benchmarks, significantly ahead of the strongest of four public systems on fourteen of them, with a mean exact-match F1 of 0.827 against 0.672 for the strongest system. We also tested it, without adaptation, on multilingual benchmarks, including two human-annotated German and Spanish clinical-style corpora, where it is competitive with the best public systems once annotation conventions are aligned, and is best in four of ten MultiGraSCCo languages; the results show that performance transfers across public benchmarks. We also analyse the data and find almost no near-duplicates and no text overlap between training and any evaluation set. The dataset, benchmark, model, generation framework and evaluation code are planned for public release upon acceptance.
