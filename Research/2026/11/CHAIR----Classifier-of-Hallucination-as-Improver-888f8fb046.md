---
title: "CHAIR -- Classifier of Hallucination as Improver"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2501.02518"
tags: ["CHAIR", "幻觉检测", "logits特征"]
---

# CHAIR -- Classifier of Hallucination as Improver

用各层token logits统计特征做监督幻觉检测，提升TruthfulQA与MMLU零样本准确率。

[阅读原文](https://arxiv.org/abs/2501.02518)

## 内容

arXiv:2501.02518v3 Announce Type: replace
Abstract: In this work, we introduce CHAIR (Classifier of Hallucination As ImproveR), a supervised framework for detecting hallucinations by analyzing internal logits from each layer of every token. Our method extracts a compact set of features such as maximum, minimum, mean, standard deviation, and slope-from the token logits across all layers, enabling effective hallucination detection without overfitting. Experiments on TruthfulQA and MMLU datasets demonstrate that CHAIR significantly improves detection accuracy, particularly in zero-shot scenarios, showcasing its robustness and generalizability. Beyond hallucination detection, CHAIR highlights the potential of using internal representations for designing advanced decoding strategies. By leveraging patterns in logits, we suggest that more sophisticated models and adaptive decoding methods could further reduce hallucinations and enhance text completion quality. CHAIR not only offers a practical solution for detecting hallucinations but also lays the groundwork for exploring richer representations in LLMs to improve their factuality and coherence.
