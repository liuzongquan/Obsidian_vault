---
title: "Beyond the Benchmark: Conditioning, Domains and Failure Modes of Qwen3-TTS"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23678"
tags: ["Qwen3-TTS", "语音克隆", "失败模式"]
---

# Beyond the Benchmark: Conditioning, Domains and Failure Modes of Qwen3-TTS

系统评测Qwen3-TTS的ICL与X-Vector克隆接口，发现领域因素解释的方差是系统选择的四倍，且韵律落后基线。

[阅读原文](https://arxiv.org/abs/2610.23678)

## 内容

arXiv:2610.23678v1 Announce Type: cross
Abstract: Qwen3-TTS reports state-of-the-art zero-shot voice cloning, but its technical report leaves open how the model should be conditioned, how it behaves outside read speech, and how it fails. We characterise its two cloning interfaces, in-context learning (ICL) and X-Vector, against Chatterbox, XTTS-v2 and F5-TTS on read, meeting, emotional and air-traffic-control (ATC) speech, using eighteen objective measures, an LLM judge, a spoofing countermeasure and a listening test. Neither interface dominates: ICL clones timbre more closely from correctly transcribed references, X-Vector clones timing, and ICL degrades sharply when a short reference transcript is wrong. Domain explains four times more variance than system choice. Qwen3-TTS leads on intelligibility and pitch register but trails on prosody, and the objective measures rank systems differently from listeners. An off-the-shelf countermeasure flags its clones no more often than genuine recordings, and on ATC radio it fails for every system. Code and audio are released.
