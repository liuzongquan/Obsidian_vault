---
title: "Rethinking the Tradeoff Between Temporal Encoding and Nonlinear Computation in Spiking Language Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10933"
tags: ["Spora", "脉冲语言模型", "二值时间编码"]
---

# Rethinking the Tradeoff Between Temporal Encoding and Nonlinear Computation in Spiking Language Models

提出Spora联合设计脉冲编码与注意力算子，四步时GLUE达76.6，较SpikeLM提升1.2分。

[阅读原文](https://arxiv.org/abs/2610.10933)

## 内容

arXiv:2610.10933v1 Announce Type: cross
Abstract: Spiking language models face a tradeoff between representing continuous semantic features over short temporal windows and retaining costly nonlinear attention operations. We introduce Spora, which jointly designs spike encodings and attention operators. Binary temporal weights let $T$ spikes represent compositional values with up to $T$ bits of capacity, compared with $O(\log\_2 T)$ bits for spike-count readout. Unipolar Binary Spiking (UBS) uses thresholds and spike-triggered residual decay to produce non-negative integer codes; Bipolar Binary Spiking (BBS) separates sign and magnitude and learns a scale for signed activations. These representations support accumulation-and-shift dot products and integer-exponent mappings in attention. With four time steps, Spora achieves 76.6 average GLUE score and 44.1 CoLA MCC, improving over SpikeLM by 1.2 and 6.2 points, respectively. Extending BBS to six steps raises these scores to 78.2 and 47.4. Conditional-decay analysis, matched-budget activation-quantization comparisons, event-workload statistics, and fixed-point evaluation further characterize the connection between encoding fidelity and computational cost.
