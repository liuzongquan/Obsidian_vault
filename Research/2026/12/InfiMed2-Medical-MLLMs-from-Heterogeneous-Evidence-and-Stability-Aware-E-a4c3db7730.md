---
title: "InfiMed2: Medical MLLMs from Heterogeneous Evidence and Stability-Aware Explanatory Supervision"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34798"
tags: ["InfiMed2", "医疗MLLM", "RLVR"]
---

# InfiMed2: Medical MLLMs from Heterogeneous Evidence and Stability-Aware Explanatory Supervision

论文构建55.68B token医疗多模态语料与稳定性感知解释监督，InfiMed2-27B在五个医疗基准平均73.72%为开源最高。

[阅读原文](https://arxiv.org/abs/2609.34798)

## 内容

arXiv:2609.34798v3 Announce Type: replace
Abstract: Medical multimodal large language models (MLLMs) need both diverse medical evidence and supervision that connects visual findings to medical knowledge. Continued pretraining (CPT) must combine sources whose useful evidence can be obscured by extraction errors, missing figure context, or web noise. In supervised fine-tuning (SFT), short visual question answering (VQA) targets specify the answer but rarely explain which findings support it. To address these problems, we organize medical e-books, biomedical literature, and medical webpages through source-specific curation and combine them with general replay in a 55.68B-token corpus for approximately 55B tokens of warmup-stable CPT. For SFT, stability-aware response regeneration routes questions by reference-answer recovery and uses answer-masked reconstruction with correctness-constrained selection to build explanatory targets. Across five medical multimodal benchmarks, InfiMed2-4B reaches 66.73% mean accuracy after reinforcement learning with verifiable rewards (RLVR), surpassing Qwen3.5-9B. InfiMed2-27B reaches 73.72%, the highest mean among the evaluated open-weight models. Our methods for organizing evidence and constructing explanatory supervision, together with the resulting InfiMed2 models, provide a foundation for studying how medical MLLMs learn from visual evidence and use it to explain their answers.
