---
title: "MuseBench: Benchmarking Intent-Level Audiovisual Arts Understanding in MLLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.30026"
tags: ["MuseBench", "多模态基准", "艺术意图理解"]
---

# MuseBench: Benchmarking Intent-Level Audiovisual Arts Understanding in MLLMs

发布4016题视听艺术意图理解基准，34个MLLM最高64.62%，低于人类专家87.18%。

[阅读原文](https://arxiv.org/abs/2606.30026)

## 内容

arXiv:2606.30026v2 Announce Type: replace-cross
Abstract: Audiovisual arts encompass diverse creative disciplines, including cinema, visual arts, stage performance, and game design, where artistic meaning arises from deliberate combinations of visual, auditory, and narrative elements (e.g., fear amplified through claustrophobic framing, or grief conveyed through silence and lingering close-ups). Artistic understanding extends beyond recognizing what is depicted to reasoning about why it is expressed through particular creative choices. Despite progress in multimodal large language models (MLLMs), reasoning about artistic intent remains underexplored, as existing benchmarks largely measure perceptual recognition. To address this gap, we introduce MuseBench, a benchmark for evaluating intent-level artistic understanding in MLLMs. It comprises 4,016 questions derived from video essays spanning cinematic arts, static visual arts, stage performing arts, and game arts. To capture the open-ended nature of artistic analysis at scale, the benchmark combines single-select and variable-option multi-select questions. All questions are generated and refined through a four-phase iterative pipeline combining shortcut filtering, adversarial distractors, and expert validation. We evaluate 34 MLLM versions using either video and audio transcripts (V+T) or video, native audio, and text (V+A+T). The highest observed accuracy is 64.62% (V+A+T), trailing the 87.18% human expert baseline. Further analysis reveals that native-audio models score lowest on game arts, models often recover partial interpretations but struggle to identify complete correct option sets on multi-select items, and adaptive frame-selection models trail the strongest video-specific model. These results identify artistic knowledge and complete interpretation as challenges for audiovisual models.
