---
title: "When Good Sounds Go Adversarial: Jailbreaking Audio-Language Models with Benign Inputs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.03365"
tags: ["Whisper", "音频越狱", "对抗音频"]
---

# When Good Sounds Go Adversarial: Jailbreaking Audio-Language Models with Benign Inputs

WhisperInject将有害载荷嵌入良性语音，在五种音频语言模型上实现46%至75%越狱成功率。

[阅读原文](https://arxiv.org/abs/2508.03365)

## 内容

arXiv:2508.03365v4 Announce Type: replace-cross
Abstract: Audio language models (ALMs) increasingly mediate human-AI interaction, yet safety mechanisms that rely on text or transcribed speech may overlook vulnerabilities specific to acoustic inputs. We identify an audio-native safety vulnerability: a benign spoken message can be adversarially perturbed so that human listeners still recognize the original message while the model generates harmful content. We introduce WhisperInject, a two-stage white-box attack that constructs such benign-carrier adversarial audio. In Stage 1, RL-PGD uses reward-guided optimization to discover a harmful native payload directly from the target model, removing the need to manually specify a target response. In Stage 2, masked waveform optimization embeds this payload into a benign carrier. Across five ALMs and two safety benchmarks, WhisperInject achieves average attack success rates of 46-75% on JailbreakBench and 71-81% on AdvBench under three evaluation methods. A blind listening study confirms that human listeners can correctly identify the intended benign carrier phrases. These findings reveal a mismatch between human-recognizable linguistic content and ALM behavior, motivating safety mechanisms that account for both acoustic and linguistic information.
