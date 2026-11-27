---
title: "A Graph Signal Processing Perspective on Numerical Sequence Representations in LLM In-Context Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03015"
tags: ["图信号处理", "上下文学习", "数值推理"]
---

# A Graph Signal Processing Perspective on Numerical Sequence Representations in LLM In-Context Learning

用图信号处理分析LLM上下文学习中数值序列表示，发现注意力图与隐状态谱随复杂度分化。

[阅读原文](https://arxiv.org/abs/2608.03015)

## 内容

arXiv:2608.03015v2 Announce Type: replace-cross
Abstract: Pretrained large language models (LLMs) have demonstrated in-context learning (ICL) capabilities for numerical inference over sequences serialized as text. Prior work has identified and characterized this form of numerical inference primarily through output-level evaluations such as prediction error. However, how numerical information is organized within LLM representations remains much less understood. To study this internal organization, we adopt a graph signal processing perspective in which attention induces a weighted graph over tokens, while token hidden states define signals on its nodes. Quantitative graph-spectral diagnostics and qualitative token-graph visualizations reveal that representations become more clearly differentiated by input dynamical complexity as context length increases. Simpler inputs produce attention-induced token graphs with stronger global connectivity and smoother, spectrally concentrated hidden-state signals, whereas more complex inputs produce more localized graphs and hidden-state signals with broader spectral support and greater high-frequency energy. These diagnostics and visualizations offer an interpretable view of the internal structure associated with numerical ICL, beyond what output-level prediction error alone reveals. Together, these findings point to systematic, context-dependent internal signatures associated with numerical ICL that are qualitatively conserved across model families.
