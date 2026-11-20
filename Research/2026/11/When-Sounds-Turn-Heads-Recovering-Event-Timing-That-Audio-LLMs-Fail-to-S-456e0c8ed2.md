---
title: "When Sounds Turn Heads: Recovering Event Timing That Audio LLMs Fail to Say"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25960"
tags: ["音频LLM", "头引导解码", "事件计时"]
---

# When Sounds Turn Heads: Recovering Event Timing That Audio LLMs Fail to Say

发现部分注意力头能追踪声音时间位置，提出免训练的头引导解码，将mIoU从0.07-0.36提升至0.48-0.56。

[阅读原文](https://arxiv.org/abs/2611.25960)

## 内容

arXiv:2611.25960v1 Announce Type: cross
Abstract: Audio LLMs can know when a queried sound occurs but fail to say it. We find a few attention heads that track the queried sound: they shift when the query changes, follow the sound when it moves, and removing or blocking them often hurts the model's timestamps. Yet the answer does not express what they track. Intervals read directly from these heads outperform the model's original answer and recover events that its timestamps miss. To bring this timing into the answer, we introduce head-guided decoding, which needs no training. It keeps the model's decision on whether the sound is present and rescores its candidate timestamps with a prior from these heads. Heads selected on development data transfer unchanged to new recordings and free-text queries, where head-guided decoding improves the timestamps of three audio LLMs, scores above their head readout on every benchmark, and, in most settings, outperforms random-head guidance. On recordings released after the models were trained, head-guided decoding raises mIoU from 0.07-0.36 to 0.48-0.56. These results suggest that poor temporal answers in audio LLMs partly reflect a failure to say rather than to hear, and that the model's own attention can close part of this gap.
