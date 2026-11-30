---
title: "GenAV-1.5M: Scaling In-the-Wild Audio-Visual Data for Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36699"
tags: ["GenAV-1.5M", "音视频生成", "数据集"]
---

# GenAV-1.5M: Scaling In-the-Wild Audio-Visual Data for Generation

发布154万条野外音视频片段数据集GenAV-1.5M，并验证其将视频到音频FAD从13.85降至7.88。

[阅读原文](https://arxiv.org/abs/2611.36699)

## 内容

arXiv:2611.36699v1 Announce Type: new
Abstract: Recent advances in audio-visual generation have demonstrated impressive capabilities, yet large-scale, high-quality training data with reliable audio-visual correspondence remains scarce and largely inaccessible. We introduce GenAV-1.5M, an in-the-wild dataset of 1.54 million audio-visual clips spanning 182 sound-source categories, with rich joint captions. Curating such data at scale is challenging, as audible events may lack visible sources, while speech and music can obscure meaningful audio-visual correspondence. To address these challenges, we develop a scalable, cost-effective pipeline combining zero-shot unimodal filtering, selective audio suppression, and joint audio-visual correspondence verification using open-source models. We evaluate GenAV-1.5M across video-to-audio, audio-to-video, and joint audio-visual generation. Models trained on our dataset achieve substantial improvements in generation quality, reducing Fr'echet Audio Distance from 13.85 to 7.88 for video-to-audio generation and Fr'echet Video Distance from 251.08 to 50.11 and 114.10 to 70.52 for audio-to-video and joint generation, respectively, relative to established baselines on GenAV-Test. Additional evaluations demonstrate strong performance on external benchmarks, while scaling studies and human assessments further validate the dataset's usefulness. We will release GenAV-1.5M and our curation pipeline to advance research in audio-visual generation.
