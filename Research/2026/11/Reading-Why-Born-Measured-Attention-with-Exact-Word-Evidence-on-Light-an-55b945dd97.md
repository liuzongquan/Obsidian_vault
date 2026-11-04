---
title: "Reading Why: Born-Measured Attention with Exact Word Evidence on Light and Qubits"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05355"
tags: ["Born测量", "注意力证据", "e-SNLI"]
---

# Reading Why: Born-Measured Attention with Exact Word Evidence on Light and Qubits

构建Born测量Transformer，在e-SNLI上达76.98%并可精确计算词级证据。

[阅读原文](https://arxiv.org/abs/2611.05355)

## 内容

arXiv:2611.05355v1 Announce Type: cross
Abstract: When a language model answers, we can usually only estimate why. We build a transformer in which every step is a Born measurement - attention $|\langle q|k\rangle|^4$ normalised over each row, a measured product in place of the feed-forward nonlinearity, and a Born readout. With its denominators held at their values for the input, each class probability is a polynomial in the word amplitudes, so its integrated-gradient evidence is computed by a finite quadrature with no quadrature error: the words' contributions sum to the class probability above its no-information share, to $10^{-11}$ or better. On e-SNLI natural language inference, with about 98k parameters outside the embedding, the model reaches $76.98 \pm 0.17$% test accuracy, level with a softmax transformer of the same size ($76.62 \pm 0.36$%). Deleting the word its evidence ranks first changes the answer in 45% of test pairs, out of the 53% any single deletion can change, against 32% for the softmax model explained the same way and 40% by its attention x gradient. Attention can look more like the words annotators highlighted, yet accounts for the answer less well: deleting the word it ranks first changes the Born Transformer's answer in 32% of pairs. The same weights compile exactly to optoelectronic optics and to qubits, and a coherent attention layer becomes one circuit equal to the model (852 CNOTs on 23 qubits). On IBM's ibm\_kingston, reading only the attention overlaps by Hadamard tests, the device gave the model's answers on two short test pairs and kept or changed them under deletion as the model does; the evidence itself did not yet survive the device, and we work out the shots and calibration that measuring it on hardware would need.
