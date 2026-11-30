---
title: "Babelfish: Balancing Quality and Latency in SimulST"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37088"
tags: ["Babelfish", "同声传译", "Qwen3-Omni"]
---

# Babelfish: Balancing Quality and Latency in SimulST

基于Qwen3-Omni-30B微调端到端同声传译模型Babelfish，320ms分块处理，11个测试集中10个COMET最高。

[阅读原文](https://arxiv.org/abs/2611.37088)

## 内容

arXiv:2611.37088v1 Announce Type: new
Abstract: Simultaneous speech translation requires deciding both when to translate and what to output from an incomplete speech input. We present Babelfish, an open end-to-end model for English-to-Chinese and Chinese-to-English simultaneous speech-to-text translation, fine-tuned from Qwen3-Omni-30B-A3B-Instruct. Our key idea is to derive streaming supervision from an offline model: Qwen3-Omni scores teacher-generated translations conditioned on progressively longer audio prefixes, and changes in these scores indicate when target content is likely to be supported by the observed speech. We use these signals to construct prefix-to-prefix (P2P) training data without external alignment tools, using pseudo-labels for both translations and emission times. At inference time, Babelfish processes speech in 320 ms chunks and either emits translation tokens or waits after each chunk, without voice activity detection or a separate read/write policy. A bounded audio window and text context enable translation of unsegmented streams of arbitrary length. Across 11 sentence-level and long-form test sets, Babelfish achieves the highest COMET scores on 10 sets and the highest CometKiwi scores on 9 among the evaluated systems, including Hy-SimulMT and four commercial simultaneous interpretation services. It outperforms Hy-SimulMT in COMET on all 11 sets, with average gains of 2.9 points for English-to-Chinese and 2.3 points for Chinese-to-English. Average LAAL is 1.74 s and 2.08 s for the two directions, respectively. Latency is lower than Hy-SimulMT on 7 sets. Babelfish also achieves lower reported latency than the commercial services, although their wall-clock measurements include network and server-side processing delays. These results demonstrate a strong translation quality-latency trade-off among the evaluated systems. We release the model weights and inference code.
