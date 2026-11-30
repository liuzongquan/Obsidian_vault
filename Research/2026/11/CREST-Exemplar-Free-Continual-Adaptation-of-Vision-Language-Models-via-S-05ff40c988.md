---
title: "CREST: Exemplar-Free Continual Adaptation of Vision-Language Models via Shared Subspace Flow Routing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36454"
tags: ["CREST", "持续学习", "视觉语言模型"]
---

# CREST: Exemplar-Free Continual Adaptation of Vision-Language Models via Shared Subspace Flow Routing

提出CREST框架，通过共享子空间与流匹配路由实现CLIP持续适配，MTIL达90.1%。

[阅读原文](https://arxiv.org/abs/2611.36454)

## 内容

arXiv:2611.36454v1 Announce Type: cross
Abstract: Large vision-language models such as CLIP achieve strong zero-shot transfer across diverse visual domains, yet adapting them sequentially to new tasks risks overwriting prior knowledge and degrading generalization. This challenge intensifies under class-incremental protocols, where absent task identity causes routing failures to cascade into systematic misclassification, producing a persistent performance gap between task-incremental and class-incremental continual learning. We present CREST (Continual REctifiedflow with Shared Transport), a unified framework addressing parameter efficiency, routing fidelity, and zero-shot preservation within a single cohesive design. CREST introduces a shared adapter that keeps dominant parameter count fixed across the task sequence, a flow-matchingbased router operating in the full frozen feature space to maintain discriminative routing as tasks accumulate, and a confidence-driven bypass gate that reverts the visual encoder toward the frozen backbone on out-of-distribution inputs without exemplar storage. On the MTIL benchmark spanning eleven diverse visual domains, CREST achieves 90.1% Last accuracy under the task-incremental protocol and 89.5% under class-incremental evaluation, outperforming the prior state of the art by up to 2.9 points and demonstrating that routing quality rather than adapter capacity is the binding constraint in continual vision language learning.
