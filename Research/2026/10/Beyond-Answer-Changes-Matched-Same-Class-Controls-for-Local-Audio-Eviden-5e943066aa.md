---
title: "Beyond Answer Changes: Matched Same-Class Controls for Local Audio Evidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37605"
tags: ["音频语言模型", "同类别对照", "证据定位"]
---

# Beyond Answer Changes: Matched Same-Class Controls for Local Audio Evidence

以同类别替换作为对照，量化不同类别音频事件替换引起的答案变化差异，分离波形改写影响。

[阅读原文](https://arxiv.org/abs/2610.37605)

## 内容

arXiv:2610.37605v1 Announce Type: cross
Abstract: For audio-language models, an answer change after a local sound-event edit can reflect a response to the event's class, sensitivity to waveform rewriting, or both. We compare matched same-class and different-class replacements of a queried event. Both use the same interval, level estimate, donor fitting, and crossfade, while the same-class replacement preserves the correct answer. Across 600 synthetic soundscapes and three models from two architecture families, different-class replacements produce 49.7 to 60.9 percentage points more answer changes than same-class replacements. Same-class accuracy remains within 5.2 percentage points of original accuracy. Among trials with correct original and same-class answers, soundscape-weighted selective accuracy for the inserted class is 73.7 to 81.9%, averaging eligible trials within each soundscape and then weighting eligible soundscapes equally. This protocol tests how model answers respond to local changes in event class.
