---
title: "Improving Cross-Lingual Token Representations by Adding a Pinch of SALT"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.09953"
tags: ["SALT", "跨语言编码器", "span监督"]
---

# Improving Cross-Lingual Token Representations by Adding a Pinch of SALT

提出SALT轻量后训练方法，向句级跨语言编码器注入span级监督，五个多语言token级基准中四个最优。

[阅读原文](https://arxiv.org/abs/2609.09953)

## 内容

arXiv:2609.09953v2 Announce Type: replace-cross
Abstract: Cross-lingual sentence encoders enable scalable transfer across hundreds of languages, powering applications such as translation mining and zero-shot learning in low-resource settings. Although trained for sentence-level alignment, they are increasingly also applied to token-level tasks such as hallucination detection and sequence tagging, exposing a mismatch between training and usage. We propose SALT, a lightweight post-training method that improves token representations by injecting span-level supervision into existing sentence encoders. Across five multilingual token-level benchmarks, SALT achieves the best overall results on four of them, outperforming alternative fine-tuning strategies and competitive encoders. It also improves sentence-level performance on cross-lingual retrieval and classification tasks. These results demonstrate that span-level supervision is an effective signal for improving both token and sentence representations.
