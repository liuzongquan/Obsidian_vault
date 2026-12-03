---
title: "Beyond Recognition Accuracy: Efficient CPU Streaming ASR for Dysarthric Speech"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03556"
tags: ["构音障碍ASR", "Zipformer", "CPU流式"]
---

# Beyond Recognition Accuracy: Efficient CPU Streaming ASR for Dysarthric Speech

论文基于66.1M因果Zipformer构建CPU流式构音障碍语音识别系统，Test1榜单CER 22.18%、WER 31.73%，优于34.59%基线。

[阅读原文](https://arxiv.org/abs/2612.03556)

## 内容

arXiv:2612.03556v1 Announce Type: cross
Abstract: Real-time dysarthric speech recognition is difficult because articulation varies widely across speakers while streaming systems must run under strict CPU latency limits. We present our Track 2 (Streaming ASR) system for the Speech Accessibility Project Challenge 2 (SAPC2). We fine-tuned a 66.1M-parameter causal Zipformer transducer on the SAPC2 training set, supplemented with TORGO recordings and 41,850 synthetic utterances from Qwen and Kokoro TTS. Training used randomized causal chunk sizes, SpecAugment, and acoustic perturbations. We also expanded the vocabulary from 500 to 510 tokens to emit digits directly while keeping the original token IDs intact. For CPU deployment, we exported the model to mixed-precision INT8 ONNX and streamed 100-ms audio chunks through sherpa-onnx. On the official Test1 leaderboard, our greedy model reached 22.18% CER and 31.73% WER, beating the 34.59% CER baseline, with a 1.38 s median stable first-token latency and 117 ms last-token delay. On a 100-recording local subset, 4-path beam search further lowered WER to 19.47% (12.59% CER). Perceptual annotations of 437 samples show that recognition errors track perceived speech clarity (19.30% WER on clear vs. 57.28% on unclear speech) at least as strongly as medical etiology. Finally, we introduce Cadrate ASR, a 2.70M-parameter dual-rate CNN-GRU prototype that cuts CPU compute time below Zipformer, highlighting the trade-off between raw inference speed and recognition accuracy.
