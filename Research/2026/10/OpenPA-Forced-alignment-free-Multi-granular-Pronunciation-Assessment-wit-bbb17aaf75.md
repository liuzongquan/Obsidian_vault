---
title: "OpenPA: Forced-alignment-free Multi-granular Pronunciation Assessment with Mixed-transcript Adaptation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13826"
tags: ["OpenPA", "发音评估", "强制对齐"]
---

# OpenPA: Forced-alignment-free Multi-granular Pronunciation Assessment with Mixed-transcript Adaptation

提出OpenPA无需强制对齐的多粒度发音评估框架，用Whisper交叉注意力联合预测词级与句级分数。

[阅读原文](https://arxiv.org/abs/2610.13826)

## 内容

arXiv:2610.13826v1 Announce Type: cross
Abstract: Recent advances in automatic pronunciation assessment (APA) have driven a shift from scripted to free-form assessment. However, existing methods often rely on multi-stage pipelines with forced alignment and separate feature extractors, limiting their practicality across response settings. In light of this, we propose OpenPA, a novel APA framework that leverages Whisper's cross-attention mechanism to jointly predict word- and utterance-level pronunciation scores without forced alignment. Through mixed-transcript adaptation and adaptive substitution weighting, OpenPA accommodates heterogeneous transcripts across closed- and open-response settings within a single model. Trained solely on speechocean762, OpenPA achieves the strongest overall performance among evaluated systems under in-domain closed and simulated open-response conditions, while maintaining its performance zero-shot on MultiPA. An additional cross-task evaluation on oral-cancer speech suggests its potential applicability beyond non-native speech.
