---
title: "When Synthetic Speech Is All You Have: Better Call GRPO"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.08409"
tags: ["GRPO", "合成语音ASR", "WER降40%"]
---

# When Synthetic Speech Is All You Have: Better Call GRPO

论文用GRPO在纯合成语音上适配ASR，WER相对SFT下降40%（36.71%→22.09%），SFT后接GRPO可降45%。

[阅读原文](https://arxiv.org/abs/2607.08409)

## 内容

arXiv:2607.08409v2 Announce Type: replace-cross
Abstract: LLM-based ASR adapted to regulated domains such as banking is bottlenecked by privacy: real speech is costly and legally constrained to collect, making synthetic text-to-speech (TTS) an attractive substitute. Yet synthetic speech stays acoustically mismatched with real recordings, and work on this gap has stayed within supervised fine-tuning (SFT). We instead turn to reinforcement learning, and show that Group Relative Policy Optimization (GRPO) extracts far more from the same synthetic speech than SFT. Synthetic-only adaptation of the model with GRPO, a critic-free method rewarding low-WER hypotheses, reduces WER by 40% relative to SFT (36.71%$\to$22.09%), and an SFT-then-GRPO combination pushes this further to 45%. We trace the gain to behavior rather than representation: GRPO reduces insertion errors by improving stopping calibration and speech-to-text alignment by better anchoring attention to audio, leaving early-layer representations intact. When synthetic speech is the main resource, reinforcement learning should be preferred over supervised fine-tuning.
