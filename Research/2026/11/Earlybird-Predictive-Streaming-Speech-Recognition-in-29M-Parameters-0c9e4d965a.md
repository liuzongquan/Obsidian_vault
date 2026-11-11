---
title: "Earlybird: Predictive Streaming Speech Recognition in 29M Parameters"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14421"
tags: ["Earlybird", "流式ASR", "29M参数"]
---

# Earlybird: Predictive Streaming Speech Recognition in 29M Parameters

29M参数流式识别器Earlybird可在词说完前约90ms预测该词，六个测试集上均领先现有流式模型。

[阅读原文](https://arxiv.org/abs/2611.14421)

## 内容

arXiv:2611.14421v1 Announce Type: cross
Abstract: Streaming speech recognizers output a word only after the speaker has finished it, typically 90-400 ms later. For a voice agent every millisecond counts: the sooner the words are outputted, the sooner the agent can start a search or plan its reply. We present Earlybird, a 29M-parameter streaming recognizer (16.8 MB at 4 bits). Earlybird learns from audio cut off at random points, including partway through a word, and is asked to predict every word that is due by then in full, plus a guess of the next two words. Its raw token probabilities give a confidence for every word including the one still being spoken. On clean audiobook speech (LibriSpeech test-clean), the median word is predicted correctly 90 ms before the speaker finishes it, while released streaming models get it 90 to 400 ms after it ends. Earlybird is the earliest on all six test sets we time, covering audiobooks, TED talks, public speech, earnings calls, and synthetic speech. On the same audiobooks, 69% of words are predicted correctly before they end, against 3-25% for the other models. For words still being spoken, confidence is calibrated, with an expected calibration error (ECE) of 3.7 to 5.5. On the eight English Open ASR Leaderboard sets, it is more accurate than Moonshine Tiny on every set and roughly ties Whistle, a model of the same size.
