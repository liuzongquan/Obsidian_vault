---
title: "Where More Than Which: Distilling Tag-Contrastive Guidance for Non-Verbal Vocalizations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35660"
tags: ["VoxCPM2", "非语言发声", "标签对比引导"]
---

# Where More Than Which: Distilling Tag-Contrastive Guidance for Non-Verbal Vocalizations

提出标签对比引导TCG，将VoxCPM2非语言发声类别实现率从40.6%提升至50.5%。

[阅读原文](https://arxiv.org/abs/2611.35660)

## 内容

arXiv:2611.35660v1 Announce Type: cross
Abstract: An inline vocalization tag specifies both where a sound should occur and which sound it should be. In VoxCPM2, adding a tag brings non-verbal vocalization (NV) placement close to that in real recordings, yet the requested class occurs about 20 percentage points less often. Likelihood fine-tuning strengthens the model's preference for the correct tag under teacher forcing but yields little improvement in sampled class realization. We introduce tag-contrastive guidance (TCG), which compares predictions for two texts differing only at the tag. Distilling the contrast into the flow-matching target lets the student use ordinary decoding. The distilled model raises class realization from 40.6% to 50.5% under an NV-aware recognizer and from 36.5% to 52.1% under an audio LLM judge. Character and word error rates rise by 0.9 and 0.3 points. In blind comparisons of NV accuracy, ten listeners preferred the distilled model in 48% of judgments and the baseline in 15%. Audio samples are available at https://coding-sharks.github.io/TCG-VoxCPM2-demo/.
