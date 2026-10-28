---
title: "Decoupling and Regulating Modality Heads for Fake News Detection under Missing Modality"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.09711"
tags: ["HMDR", "缺失模态", "假新闻检测"]
---

# Decoupling and Regulating Modality Heads for Fake News Detection under Missing Modality

提出头级模态解耦与调控HMDR，提升多模态大模型在缺失模态下的假新闻检测。

[阅读原文](https://arxiv.org/abs/2604.09711)

## 内容

arXiv:2604.09711v2 Announce Type: replace-cross
Abstract: Multimodal news often loses its image or text as it spreads across Web platforms. Existing methods treat this as information loss, assuming that the original veracity label remains valid. This assumption fails for fake news reusing authentic material, whose remainder may be genuine. Detectors should therefore decouple modality cues and adapt their contributions to modality availability. However, coarse news labels provide little guidance for modality decoupling, while training on complete inputs can induce modality bias. To address these challenges, we propose Head-wise Modality Decoupling and Regulation (HMDR) for multimodal large language models. First, Modality Head Decoupling decouples modality representations through soft head grouping by attention preference. Second, Modality Head Regulation regulates head contributions through compensation for imbalanced modality attention. Finally, Modality Invariance Learning promotes invariance by aligning representations of each modality under replacement of the other. Experiments on two benchmarks show that HMDR improves detection under missing modalities while maintaining performance on complete inputs.
