---
title: "Auto-BiRQ: Automatic Self-Label Selection Bilevel Random Quantization for Speech SSL"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00731"
tags: ["语音SSL", "双层优化", "伪标签"]
---

# Auto-BiRQ: Automatic Self-Label Selection Bilevel Random Quantization for Speech SSL

提出BiRQ与Auto-BiRQ双层自监督语音框架，复用编码器生成伪标签并自动选择标注层。

[阅读原文](https://arxiv.org/abs/2612.00731)

## 内容

arXiv:2612.00731v1 Announce Type: cross
Abstract: Speech is a rich signal, and labeled audio-text pairs are costly to obtain, making self-supervised learning essential for scalable speech representation learning. A core challenge is generating pseudo-labels that are both informative and efficient: HuBERT-style targets improve downstream performance but rely on external encoders and multi-stage pipelines, while BEST-RQ achieves simplicity at the cost of weaker labels. We propose BiRQ, a bilevel self-supervised learning framework that reuses part of the encoder to generate pseudo-labels. Intermediate representations are discretized by a random-projection quantizer to produce enhanced labels, while anchoring labels to the raw input stabilizes training. Training is cast as a first-order bilevel problem solved end-to-end with differentiable Gumbel-softmax targets, so the pipeline needs no external label encoder and reduces memory cost. Building on BiRQ, we propose Auto-BiRQ, which learns the labeling layer jointly with the encoder. The best layer shifts across architectures and datasets. We relax nested layer selection into a single softmax-weighted objective trained by the same single-loop solver and prove that its solution is $\epsilon$-optimal for the original selection problem and concentrates on one layer. On the 960-hour LibriSpeech, 150-hour AMI, and 5,000-hour YODAS benchmarks, BiRQ improves over BEST-RQ on 137M, 155M, and 275M Conformers, while Auto-BiRQ learns a selection that concentrates on a single layer and matches BiRQ's performance.
