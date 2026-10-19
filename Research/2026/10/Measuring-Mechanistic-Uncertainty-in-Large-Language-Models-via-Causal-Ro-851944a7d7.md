---
title: "Measuring Mechanistic Uncertainty in Large Language Models via Causal Robustness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22636"
tags: ["机制不确定性", "因果鲁棒性", "Jacobian Lens"]
---

# Measuring Mechanistic Uncertainty in Large Language Models via Causal Robustness

论文提出因果鲁棒性边际衡量LLM机制不确定性，错误回答对应更小边际。

[阅读原文](https://arxiv.org/abs/2610.22636)

## 内容

arXiv:2610.22636v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used in critical domains, where their susceptibility to hallucinations makes reliable and interpretable uncertainty quantification essential. We introduce the concept of mechanistic uncertainty, which characterizes uncertainty through the stability of the internal mechanisms supporting a model's response. We propose the causal robustness margin, defined as the minimum internal intervention required to deviate the model's output, and operationalize it using Jacobian Lens (Jlens) concept steering vectors. Across three open-source models and five question-answering datasets, we show incorrect and uncertain responses exhibit smaller margins, indicating greater sensitivity to internal interventions, and the causal robustness margin complements conventional output-based uncertainty methods. Finally, in a controlled knowledge injection experiment, correctly learned facts show increased margins after training, suggesting that causal robustness provides a mechanistically grounded signal of uncertainty.
