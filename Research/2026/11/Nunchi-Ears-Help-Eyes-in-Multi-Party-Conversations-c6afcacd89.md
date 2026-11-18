---
title: "Nunchi: Ears Help Eyes in Multi-Party Conversations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23115"
tags: ["Nunchi", "注视目标", "多方对话"]
---

# Nunchi: Ears Help Eyes in Multi-Party Conversations

发布SORBET多方对话注视基准并提出Nunchi，融合语音与话轮线索使注视对象识别提升4.8个百分点。

[阅读原文](https://arxiv.org/abs/2611.23115)

## 内容

arXiv:2611.23115v1 Announce Type: cross
Abstract: Identifying whom a person looks at is central to understanding multi-party conversations, yet gaze geometry alone becomes ambiguous as more people appear. Conversations offer cues that geometry lacks, such as who is speaking and what is said, but no gaze dataset provides them for many multi-party scenes. We introduce SORBET, a benchmark of 3,340 samples from 1,578 clips with synchronized speech, transcripts, and attended person labels, covering more multi-party scenes than existing gaze datasets. Prior gaze models struggle to use these cues, which come in different forms, must be linked to the right person, and can conflict with gaze geometry. We propose Nunchi, a framework that constructs a text prompt from the transcript and the outputs of gaze and speaker models, links every cue to the candidates with shared labels, and lets a vision-language model (VLM) weigh gaze geometry against conversational cues to identify the attended person. Nunchi outperforms the strongest existing method by 4.8 percentage points. On SORBET, conversational cues help whereas additional visual cues do not, and the gains hold across three VLMs, with automatic transcripts, and on two existing datasets.
