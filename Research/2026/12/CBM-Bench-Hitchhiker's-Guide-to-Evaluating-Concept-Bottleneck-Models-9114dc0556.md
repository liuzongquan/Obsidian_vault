---
title: "CBM-Bench: Hitchhiker's Guide to Evaluating Concept Bottleneck Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39151"
tags: ["CBM-Bench", "概念瓶颈模型", "空间定位"]
---

# CBM-Bench: Hitchhiker's Guide to Evaluating Concept Bottleneck Models

提出统一评测套件CBM-Bench，从空间定位、信息泄漏等维度评估概念瓶颈模型。

[阅读原文](https://arxiv.org/abs/2611.39151)

## 内容

arXiv:2611.39151v1 Announce Type: new
Abstract: Concept Bottleneck Models (CBMs) aim to make predictions explainable and interventional by routing decisions through human-understandable concepts without sacrificing performance. Recent studies have revealed failure modes that undermine these promises, including information leakage and weak spatial grounding. However, CBMs are still most often judged by concept and task accuracy alone, while complementary properties that probe these failure modes are evaluated only partially and without a unified protocol. Thus, we introduce CBM-Bench, a unified suite of metrics for evaluating CBMs beyond accuracy. For supervised CBMs, CBM-Bench evaluates five key properties: (i) spatial grounding and locality, (ii) information leakage, (iii) purity of learned concepts, (iv) output completeness, and (v) semantic coherence. For unsupervised CBMs, CBM-Bench evaluates four complementary properties: (i) output completeness, (ii) semantic coherence, (iii) polysemanticity, and (iv) dictionary disentanglement. Beyond unifying existing metrics, CBM-Bench introduces new metrics that better capture the purity and monosemanticity of concepts. Applying these metrics to representative supervised and unsupervised CBMs reveals failure modes and trade-offs that are not visible from concept and task accuracy alone. In supervised models, strong concept and task accuracy can coincide with weak spatial grounding, low semantic coherence, and information leakage. In unsupervised models, CBM-Bench highlights the advantages of SAE-based CBMs in discovering more monosemantic and semantically coherent concepts. Overall, our work offers a practical, extensible suite of metrics for analyzing CBM behavior beyond accuracy, enabling interpretability claims to be supported by a standardized suite of complementary metrics. Code is available at: https://github.com/eyad-al-shami/CBM-Bench
