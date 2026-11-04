---
title: "ReListen: Training-Free Evidence Localization in Hour-Long Audio with Frozen Audio Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04480"
tags: ["ReListen", "音频证据定位", "免训练"]
---

# ReListen: Training-Free Evidence Localization in Hour-Long Audio with Frozen Audio Language Models

冻结音频语言模型自行扫描长录音定位证据，VoiceGiraffe上88.5%问题选中区间覆盖标注证据，优于转录检索9.2分。

[阅读原文](https://arxiv.org/abs/2611.04480)

## 内容

arXiv:2611.04480v1 Announce Type: new
Abstract: Audio language models are meant to answer questions from the audio itself, but an hour-long recording rarely fits in their context, and the answer often depends on a few seconds of it. Transcribing the recording first makes it fit but discards sounds and voices, while systems that return to the audio must be trained for this behavior. We propose ReListen, a training-free method in which a frozen audio language model finds its own evidence before answering. In a Jev-style scan, the model scores each 20-second window by the probability that it helps answer the question, and it then answers from the highest-scoring minute. This minute overlaps the annotated evidence far more often than transcript retrieval, for 88.5% of VoiceGiraffe questions. Without any change, the same scan also grounds events on LAT-Bench as well as a model trained for temporal grounding. Answering from it matches or exceeds hearing the whole recording with a small fraction of the audio, and on VoiceGiraffe it exceeds a transcript of the whole recording by 9.2 points. The selected evidence is also worth hearing rather than reading. Given the same excerpts, reading their transcript matches listening on speech content, but listening is clearly more accurate on questions about sounds and voices. Moreover, ReListen answers faster than every transcript-based system, and its memory stays constant even for recordings too long to hear whole on one GPU. Therefore, a frozen audio language model can search hour-long recordings by itself, without a transcript or additional training.
