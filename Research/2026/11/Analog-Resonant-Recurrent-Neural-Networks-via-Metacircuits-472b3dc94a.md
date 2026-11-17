---
title: "Analog Resonant Recurrent Neural Networks via Metacircuits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.17277"
tags: ["模拟谐振RNN", "超电路", "神经形态硬件"]
---

# Analog Resonant Recurrent Neural Networks via Metacircuits

用耦合谐振器超电路实现模拟谐振循环神经网络，可实时分类触觉、声学与振动信号并驱动下游硬件。

[阅读原文](https://arxiv.org/abs/2604.17277)

## 内容

arXiv:2604.17277v2 Announce Type: replace-cross
Abstract: Physical neural networks offer a promising route to fast and energy-efficient edge intelligence by embedding computation in the intrinsic dynamics of materials and devices. However, processing temporal signals requires recurrent networks with memory, whose trained dynamics are hard to reproduce faithfully in physical systems. Here we present an analog resonant recurrent neural network (R$^2$NN) implemented as a metacircuit of coupled local resonators. A reformulated mechanical-electrical analogy based on frequency-dependent negative resistances maps a trained network one-to-one onto the metacircuit, with every trainable parameter realized as a resistance. Training tunes local resonances and global resistive couplings so that past responses persist as recurrent memory and interfere with incoming inputs, and the resulting impedance landscape routes different frequencies to distinct outputs. Exploiting this recurrent memory, the metacircuit solves a temporal-parity task whose output depends on the entire input history. Building on the learned frequency selectivity, stand-alone R$^2$NN systems classify raw tactile, acoustic and vibration signals in real time and directly drive downstream hardware. This work establishes engineered locally resonant dynamics as a physical substrate for recurrent neural computation and opens a route to compact, low-latency neural hardware for machine intelligence at the edge.
