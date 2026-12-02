---
title: "BA: Right Words, Wrong Dialect. Standard Metrics Pick the Wrong Model for Egyptian Arabic Voice Cloning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01343"
tags: ["埃及阿拉伯语", "语音克隆", "方言"]
---

# BA: Right Words, Wrong Dialect. Standard Metrics Pick the Wrong Model for Egyptian Arabic Voice Cloning

指出标准指标会选错埃及阿拉伯语语音克隆模型，提出BA引擎在不改权重下降低CER并保留方言。

[阅读原文](https://arxiv.org/abs/2612.01343)

## 内容

arXiv:2612.01343v1 Announce Type: cross
Abstract: Open zero-shot voice-cloning models are chosen on intelligibility (the character error rate, CER, of a speech recogniser), speaker similarity and predicted quality. For a dialect, none of these measures what listeners notice first. We evaluated seven open models in nine configurations on colloquial Egyptian Arabic, with every metric calibrated on real speech and a dialect bar set relative to real colloquial Egyptian. Among the licence-eligible base models, choosing by lowest CER, highest speaker similarity or highest predicted quality selects a Chatterbox model that fails the dialect bar in 93%, 95% and >99% of bootstrap resamples over texts and voices. Over three seeds on held-out sentences, VoxCPM2 and Chatterbox V3 cannot be told apart by CER or speaker similarity, and predicted quality prefers Chatterbox V3, yet a dialect classifier labels 85% of VoxCPM2's outputs Egyptian and 26% of Chatterbox V3's; a second classifier, trained on different data, agrees, and so do 18 native listeners in a blind test (1.96 against 3.83 on a five-point Egyptian scale). Our own selection rule, committed before any model ran, ranked by CER and chose the non-Egyptian model; we report its amendment. On VoxCPM2 we build BA, an engine that leaves the weights unchanged and adds Egyptian number normalisation, a loanword policy, automatic reference transcription, reference screening and checked long-text generation. On held-out sentences BA lowers CER from 0.060 to 0.029 and raises speaker similarity from 0.710 to 0.768, matching Chatterbox V3's CER while keeping the dialect. Ablations trace the gain to the automatic transcript and show that the Egyptian number normaliser is invisible to CER. BA is released with a consent step, no storage of uploads and a watermark on every output. It is named after the ancient Egyptian ba, the part of the soul that carries a person's individuality.
