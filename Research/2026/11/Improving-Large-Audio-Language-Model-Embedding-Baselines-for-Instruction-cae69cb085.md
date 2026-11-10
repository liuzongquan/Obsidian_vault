---
title: "Improving Large Audio-Language Model Embedding Baselines for Instruction-Aware Speech Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09122"
tags: ["IRIS-Embed", "语音检索", "指令感知"]
---

# Improving Large Audio-Language Model Embedding Baselines for Instruction-Aware Speech Retrieval

论文提出IRIS-Embed把大型音频语言模型适配为指令感知语音检索嵌入，INSPIRE上Recall@50达62.92%，最强基线为45.15%。

[阅读原文](https://arxiv.org/abs/2611.09122)

## 内容

arXiv:2611.09122v1 Announce Type: cross
Abstract: Speech retrieval finds relevant spoken documents given a spoken query. The spoken query alone may not reveal the retrieval goal, such as finding an answer or matching speaker identity. Instruction-aware speech retrieval expresses this goal through a natural-language text instruction. Large audio-language models (LALMs) effectively process speech and text, and our analysis shows that different retrieval requirements favor hidden states from different audio-encoder layers. We introduce IRIS-Embed, which adapts LALMs into embedding models through contrastive training and instruction-aware audio layer weighting. We construct about 900K training samples from real data and synthetic data, with instructions expressing requirements for one or more speech attributes. On INSPIRE, an instruction-aware speech retrieval benchmark, IRIS-Embed consistently outperforms the corresponding LALM baselines. The best model achieves 62.92% macro-average Recall@50, surpassing the strongest baseline at 45.15%. Controlled comparisons demonstrate instruction awareness and the benefits of audio layer weighting. On MAEB, a massive audio embedding benchmark, macro-average gains of 9.4-19.8 points over the corresponding baselines show generalization beyond speech retrieval.
