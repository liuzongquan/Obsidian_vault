---
title: "Representation Before Training: A Practical Benchmark for Generative Medical Event Model Tokenization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.16775"
tags: ["医学事件token化", "MIMIC-IV", "表征基准"]
---

# Representation Before Training: A Practical Benchmark for Generative Medical Event Model Tokenization

在156个模型上基准医学事件token化方案，融合码值token显著提升多项预测，CLIF映射减少71%训练token。

[阅读原文](https://arxiv.org/abs/2604.16775)

## 内容

arXiv:2604.16775v4 Announce Type: replace-cross
Abstract: Generative medical event models use tokenized sequences of patient timelines as input, but practical guidance on the many decisions around tokenization is limited because most studies keep the tokenizer fixed while scaling architecture or data. We benchmark quantization granularity, reference-range anchoring, code--value fusion, numeric and temporal encodings, and schema harmonization across 156 models. Using both Llama-3.2-style and Qwen3-style architectures, all models were trained on full MIMIC-IV hospitalizations from three initialization seeds under a shared training recipe, and linear probes evaluated frozen 24-hour representations across eight binary and regression outcome families during hours 24--48. Fused tokens pairing codes with value deciles produced statistically significant gains in six of eight families over unfused deciles, including all four regression families ($+0.032$ to $+0.114$ Spearman correlation) and vital-signs classification ($+0.033$ AUROC), with 38 of 48 comparisons significant across all six quantization schemes (seven of eight families). Next-token training organized unfused and fused centile embeddings into ordered trajectories and made clinical reference ranges linearly decodable in unfused centiles (93--97\% accuracy). Neither reference-range anchoring nor finer quantization consistently improved 24-hour probes. Event order and admission-relative RoPE shortened inputs while marginally raising all eight family means over explicit time tokens (five and four statistically significant). Mapping native input to the Common Longitudinal Intensive Care Unit Data Format (CLIF) cut training tokens by 71.4\% and vocabulary size by 97.8\%, with statistically significant gains in four of eight families. These findings show that compact, expert-curated tokenizations can outperform more granular and continuous alternatives under a shared training recipe.
