---
title: "VISAI OpenSpeech: An Encoder-Decoder ASR Model with Adjustable Inference Cost"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41102"
tags: ["VISAI OpenSpeech", "泰语ASR", "337M"]
---

# VISAI OpenSpeech: An Encoder-Decoder ASR Model with Adjustable Inference Cost

发布337M参数泰英中语音识别模型，单检查点支持三种解码设置，泰语基准加权CER 13.48%，并开源权重与ONNX服务。

[阅读原文](https://arxiv.org/abs/2611.41102)

## 内容

arXiv:2611.41102v1 Announce Type: cross
Abstract: We present VISAI OpenSpeech, a 337M-parameter speech recognition model for Thai, English and Chinese, and VISAI OpenSpeech Streaming, its streaming variant. The model combines a FastConformer encoder with a connectionist temporal classification (CTC) head and an attention decoder, so one checkpoint supports three decoding setups that trade speed for accuracy at serving time. We train it on 71.5k hours of speech from public corpora and in-house data. On a six-group Thai benchmark, beam search reaches a weighted character error rate (CER) of 13.48%, lower than every open model and all but one of the commercial services we evaluated. On one V100 GPU under load, our server runs at 637 times real time with greedy CTC (15.23% CER) and 241 times with beam search. The streaming variant reaches 15.21% CER with greedy CTC at 1,040 ms look-ahead. We release the weights and an ONNX inference server that supports word boosting and WebSocket streaming.
