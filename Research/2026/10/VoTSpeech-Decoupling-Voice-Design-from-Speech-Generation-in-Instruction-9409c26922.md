---
title: "VoTSpeech: Decoupling Voice Design from Speech Generation in Instruction-Following TTS"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14694"
tags: ["VoTSpeech", "TTS", "声音潜变量"]
---

# VoTSpeech: Decoupling Voice Design from Speech Generation in Instruction-Following TTS

VoTSpeech用显式声音潜变量将音色设计与语音生成解耦，支持文本驱动音色。

[阅读原文](https://arxiv.org/abs/2610.14694)

## 内容

arXiv:2610.14694v1 Announce Type: cross
Abstract: Instruction-following text-to-speech (TTS) typically leaves voice design implicit, as conventional speaker embeddings encode reference audio rather than text-driven targets. We propose VoTSpeech, which decouples voice design from speech generation via an explicit intermediate voice latent. Built on a shared language model backbone, VoTSpeech first predicts a continuous voice latent from text instructions using a flow-based module. This latent serves as a shared condition for both the language model and the Acoustic DiT, guiding autoregressive sequence modeling and acoustic latent generation, respectively, before an audio VAE decoder converts the acoustic latents into waveforms. To capture speaker identity and complementary acoustic nuances, the voice latent is jointly supervised by speaker embeddings and temporally pooled audio VAE features. With task-specific adaptation, VoTSpeech performs strongly on InstructTTSEval-ZH, demonstrating competitive capabilities against strong open-source models while maintaining high naturalness. These results confirm that explicit voice latent design and its conditioning interface effectively empower text-driven voice design for controllable speech synthesis. Code, model, and audio samples are available at https://github.com/ywbn/VoTSpeech .
