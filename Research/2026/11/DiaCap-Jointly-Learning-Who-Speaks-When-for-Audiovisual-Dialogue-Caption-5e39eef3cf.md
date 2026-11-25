---
title: "DiaCap: Jointly Learning Who Speaks When for Audiovisual Dialogue Captioning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33153"
tags: ["DiaCap", "对话字幕", "音视频说话人"]
---

# DiaCap: Jointly Learning Who Speaks When for Audiovisual Dialogue Captioning

提出DiaCap音视频对话字幕模型，时间戳准确率76.59，显著优于Gemini 4 Argon的42.76。

[阅读原文](https://arxiv.org/abs/2611.33153)

## 内容

arXiv:2611.33153v1 Announce Type: cross
Abstract: We present DiaCap, an audiovisual LLM for comprehensive dialogue captioning, which produces the transcript, timestamps, and a visual description of the speaker for every utterance in a video. Considering that utterance timing and audiovisual diarization are tightly coupled, DiaCap unifies the tasks in a single model, trained in two complementary stages. First, we train DiaCap on 225K curated clips, using synthetic captions that densely label every utterance in detail. Second, we further refine the model via reinforcement learning on 2.9K human-corrected clips, using fine-grained feedback that directly evaluates utterance timing, speaker grouping, and speaker binding. On DiaDemBench, which we extend with utterance-level timestamps and subtitle redaction, both DiaCap with off-the-shelf transcripts and its end-to-end variant DiaCap-E2E achieve strong results. Specifically, DiaCap performs on par with Gemini 4 Argon in audiovisual diarization while clearly outperforming it in timestamp accuracy (76.59 vs. 42.76 TIME). It also maintains strong diarization on multilingual and minute-long videos, and transfers to audiovisual question answering.
