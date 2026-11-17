---
title: "Distilling Knowledge from Search: Decoder Model Factory for Quantum LDPC Codes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41398"
tags: ["GraphMP", "量子LDPC", "解码器模型工厂"]
---

# Distilling Knowledge from Search: Decoder Model Factory for Quantum LDPC Codes

提出可跨码族迁移的图消息传递解码器与模型工厂范式，最大码块下错误率更低、吞吐约为Relay-BP的20倍。

[阅读原文](https://arxiv.org/abs/2610.41398)

## 内容

arXiv:2610.41398v2 Announce Type: replace-cross
Abstract: We introduce GraphMP, a learning-based message-passing decoder for quantum low-density parity-check codes that transfers without fine-tuning across code families, code sizes, physical error rates, and noise models. Its local message passing keeps computation scalable as the decoding graph grows. We further embed GraphMP in a beam-search algorithm that progressively refines candidate error patterns, trading additional decoding time for lower logical error rates. To turn this decoding effort into lasting improvements, we propose the decoder model factory, a paradigm for training successive models on data collected by earlier models during decoding. In our implementation, verified search trajectories provide reusable training data for distilling knowledge into subsequent models. Across generations, the model factory yields a search-enhanced decoder that is broadly competitive with Relay-BP. On the largest code block, which encodes $4612$ logical qubits, it achieves a lower logical error rate and about $20$ times the decoding throughput of the standard Relay-BP baseline. These results motivate a coupled quantum-classical architecture with two interacting cycles: rapid decoding protects quantum information, while slower learning adapts the models to changing noise conditions. The long-term vision is a scalable decoder model factory that continually produces high-performance, low-latency decoders for evolving quantum hardware.
