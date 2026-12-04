---
title: "Paxa PoopeyASR: A Syllable-Rate Speech Recognizer for Thai and English"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05198"
tags: ["Paxa PoopeyASR", "泰语ASR", "音节速率"]
---

# Paxa PoopeyASR: A Syllable-Rate Speech Recognizer for Thai and English

发布50.5M参数泰英语音识别器，按音节分配算力，加权字错率13.33为开源模型最低。

[阅读原文](https://arxiv.org/abs/2612.05198)

## 内容

arXiv:2612.05198v1 Announce Type: new
Abstract: We introduce Paxa PoopeyASR, a 50.5M-parameter speech recognizer for Thai and English built to answer two questions: how little computation an accurate recognizer needs, and how a small recognizer can learn from a large one. On a public Thai benchmark, multilingual fine-tunes of 0.6B to 1.7B parameters are less accurate than FastConformer models of 114M and 337M parameters trained on Thai, and far slower on a CPU. Paxa PoopeyASR spends its computation per syllable: a shallow encoder at 50 frames per second predicts phones and places syllable boundaries, a deeper encoder runs once per syllable, about 4.4 times per second, and a CTC decoder writes the characters. In training, distillation heads at both rates match intermediate layers of the Qwen3-ASR audio encoder, and all text is learned from transcripts. On six public Thai test sets, the benchmark scores Paxa PoopeyASR at a weighted character error rate of 13.33, the lowest of the open models, against 13.48 for the 337M-parameter VISAI OpenSpeech. It costs 2.0 GFLOP per second of audio, and the benchmark times its released code at 161 times real time on 8 CPU threads, the fastest of the open models; our CPU engine with int8 weights reaches 394 on the same scale. Against a CTC recognizer of equal size and training data at 25 frames per second, it lowers the error rate by 13% relative with 39% less computation. We release its weights and inference code.
