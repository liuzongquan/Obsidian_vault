---
title: "SAGE: Semantic-Aware Gesture gEneration from Multi-modal Encoders"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02230"
tags: ["SAGE", "语义手势生成", "FSQ"]
---

# SAGE: Semantic-Aware Gesture gEneration from Multi-modal Encoders

提出SAGE融合预训练语音与语言基础模型生成语义手势，并揭示重建更准的FSQ反而生成更不真实。

[阅读原文](https://arxiv.org/abs/2612.02230)

## 内容

arXiv:2612.02230v1 Announce Type: new
Abstract: Co-speech gestures are essential for expressive virtual humans, yet generating semantically meaningful gestures, i.e.~the iconic, metaphoric, and deictic movements that convey aspects of spoken content, remains challenging. While recent methods generate convincing beat gestures, semantic gestures are underrepresented in motion-capture corpora and require language understanding that is difficult to learn from only a few dozen hours of paired speech-motion training data. We address semantic gesture generation from a representation-learning perspective. Instead of learning semantic representations solely from limited gesture corpora, we leverage pretrained speech and language foundation models and adaptively fuse prosodic and semantic cues for gesture synthesis. This improves gesture realism by 3.6% (Frechet Gesture Distance 0.55->0.53) over the state-of-the-art EMAGE baseline while preserving speech synchrony. Beyond semantic conditioning, we systematically investigate the role of the underlying discrete motion representation by comparing a learned-codebook tokenizer (VQ-VAE) with parameter-free Finite Scalar Quantization (FSQ). Our results reveal a counterintuitive trade-off: although FSQ reconstructs motion substantially more accurately (up to 43.6\% lower vertex error), it consistently produces less realistic gestures. This demonstrates that representations optimized for motion reconstruction are not necessarily well suited for generative modeling. Together, our findings identify two distinct bottlenecks in semantic gesture generation: representing semantic meaning and the representation of motion itself. Addressing either representation in isolation is insufficient, highlighting the need to jointly consider semantic and motion representations when designing realistic co-speech gesture generation systems.
