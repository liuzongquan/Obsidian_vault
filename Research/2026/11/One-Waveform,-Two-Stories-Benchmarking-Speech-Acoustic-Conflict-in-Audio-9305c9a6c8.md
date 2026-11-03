---
title: "One Waveform, Two Stories: Benchmarking Speech-Acoustic Conflict in Audio-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00325"
tags: ["SAC-Bench", "语音声学冲突", "音频语言模型"]
---

# One Waveform, Two Stories: Benchmarking Speech-Acoustic Conflict in Audio-Language Models

发布SAC-Bench评测语音内容与声学证据冲突，音频语言模型事件识别精度最多降46.5个百分点。

[阅读原文](https://arxiv.org/abs/2611.00325)

## 内容

arXiv:2611.00325v1 Announce Type: cross
Abstract: Audio-language models (ALMs) are evaluated on their understanding of both speech and environmental sounds. What remains underexplored is how they respond when spoken claims contradict acoustic evidence within the same recording. We introduce SAC-Bench, a benchmark of intra-audio speech--acoustic conflict comprising 616,031 unique clips from 188 sound-event classes across seven semantic, temporal, and spatial tasks. It pairs environmental recordings with compatible or contradictory synthesized spoken claims and includes audio-only controls where applicable. Across five open-weight ALMs evaluated on semantic and temporal tasks, high audio-only accuracy often coexists with large losses under conflicting claims; Event Identity accuracy is 24.8--46.5 percentage points lower in conflict than compatible conditions. Temporal Order failures persist even when speech follows the complete event sequence, so simultaneous speech--event masking cannot fully explain them. A spatial case study with Spatial-Omni finds lower motion accuracy associated with both spoken claims and the speech source's physical trajectory. Prompt interventions sometimes restore acoustic accuracy, but can also reduce claim-aligned answers without improving grounding or worsen performance. SAC-Bench thus separates acoustic competence, conflict robustness, and intervention effects.
