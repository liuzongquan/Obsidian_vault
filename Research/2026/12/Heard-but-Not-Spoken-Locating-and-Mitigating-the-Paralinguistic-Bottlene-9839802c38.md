---
title: "Heard but Not Spoken: Locating and Mitigating the Paralinguistic Bottleneck in Spoken Language Models with Warning-Elicited Preference Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05670"
tags: ["副语言", "偏好优化DPO", "语音语言模型"]
---

# Heard but Not Spoken: Locating and Mitigating the Paralinguistic Bottleneck in Spoken Language Models with Warning-Elicited Preference Training

定位语音语言模型的副语言瓶颈，提出警示诱导DPO，SpeechParaling-Bench胜率37%升至58.1%。

[阅读原文](https://arxiv.org/abs/2612.05670)

## 内容

arXiv:2612.05670v1 Announce Type: new
Abstract: Spoken language models (SLMs) struggle to produce paralinguistically appropriate responses in speech-to-speech interaction, but the source of these failures remains unclear. We examine three functional requirements in response generation --- perception, decision, and realization --- and find that paralinguistic attributes are linearly decodable from hidden states, but do not consistently guide appropriate response decisions. The Behavior-Warning prompting improves response content more than delivery, while attribute-related separation regarding speech realization diminishes toward the final speech-generation layers and is not reliably strengthened by prompting. We therefore propose Warning-Elicited Direct Preference Optimization, which uses the SLM's own guideline-elicited responses as preference supervision, enabling paralinguistic-aware single-pass generation without extra guidance. Our best variant improves overall win-rates against a fixed reference from 37.0% to 58.1% on SpeechParaling-Bench and from 33.2% to 53.6% on EchoMind, also surpassing its source two-pass prompting condition. Training further improves paralinguistic alignment and late-layer speech-channel separation while preserving general capability on VoiceBench.
