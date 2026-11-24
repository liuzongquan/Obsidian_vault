---
title: "SleuthVLM: Do We Really Need Audio-in-Video for Omni Video Understanding?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06083"
tags: ["SleuthVLM", "视频理解", "多轮搜索"]
---

# SleuthVLM: Do We Really Need Audio-in-Video for Omni Video Understanding?

提出不直接听音频的多轮视频理解框架，将语音转文本后由VLM搜索，平均准确率75.0%，Video-MME-v2达77.8%。

[阅读原文](https://arxiv.org/abs/2611.06083)

## 内容

arXiv:2611.06083v2 Announce Type: replace
Abstract: Omni models answer questions about videos by jointly processing sampled frames and audio in one turn, while VLMs have become strong agents that can search a video over many turns. We ask how far a model can go without hearing the audio, and present \method, a simple multi-turn harness built on such a VLM that never hears the audio directly: speech is transcribed into text, and the VLM sleuths the video without a predefined workflow. On four omni benchmarks with videos up to 90 minutes, \method achieves the best average accuracy: \textbf{75.0\%}, 2.6 points above Gemini 3.8 Flash, and it tops the Video-MME-v2 leaderboard with \textbf{77.8\%}; with Qwen3.8-27B, it is comparable to open-source omni models on short videos and better on long ones. We draw three insights: searching outperforms passive observation; agentic ability matters as much as direct audio access; and small agentic models are highly competitive. So we provide a simple but effective starting point for omni video understanding.
