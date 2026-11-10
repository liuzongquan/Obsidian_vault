---
title: "Text Grouping Changes Completion-Time Comparisons in Long-Form Simultaneous Speech Translation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12501"
tags: ["同声传译", "语音合成", "StreamAtt"]
---

# Text Grouping Changes Completion-Time Comparisons in Long-Form Simultaneous Speech Translation

研究表明文本分组方式会反转同传系统完成时间比较，XTTS-v2与Piper效应相反。

[阅读原文](https://arxiv.org/abs/2611.12501)

## 内容

arXiv:2611.12501v1 Announce Type: cross
Abstract: Does grouping translation updates before speech synthesis change the measured completion gap between two translators? We compare StreamAtt with its fixed-audio-history baseline on ten English-German talks. For each translation, we keep the intended text and its availability times fixed and vary how updates are grouped for synthesis. Four-second grouping increases StreamAtt's mean completion lead from 106.6 to 229.1 seconds with XTTS-v2, but reduces it from 169.5 to 146.5 seconds with Piper. Both produce shorter audio; different changes in playback idle account for the opposite effects. These directions recur on a separately selected twenty-talk panel. In continuing CosyVoice 3 sessions, grouping instead leaves paired audio unchanged and delays completion on nineteen of twenty blocks. A speech-timing comparison therefore needs to specify how text enters synthesis, not just which synthesizer is used. Recognition and automatic word timing describe the outputs, but do not establish translation accuracy or intelligibility.
