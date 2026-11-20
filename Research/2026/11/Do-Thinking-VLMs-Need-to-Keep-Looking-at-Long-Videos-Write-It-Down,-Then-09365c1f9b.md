---
title: "Do Thinking VLMs Need to Keep Looking at Long Videos? Write It Down, Then Look Away"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24259"
tags: ["LookAway", "长视频VLM", "KV缓存"]
---

# Do Thinking VLMs Need to Keep Looking at Long Videos? Write It Down, Then Look Away

论文提出LookAway先写时间戳笔记再丢弃视频KV缓存，以0.12-0.13倍解码成本接近完整看视频的精度。

[阅读原文](https://arxiv.org/abs/2611.24259)

## 内容

arXiv:2611.24259v2 Announce Type: replace
Abstract: Vision-language models (VLMs) reason about long videos over hundreds to thousands of tokens. Every decoding step re-reads the key-value (KV) cache of the entire video. Must the model keep looking while it reasons? In LookAway, the model first writes timestamped notes on what the question needs and then puts the video away. Once the notes close, the inference engine hides the video's KV cache for the rest of the response. Across both hybrid and pure-attention VLMs, dependence on the video is concentrated early in the response. On Qwen3.6-27B, writing notes preserves accuracy better than free reasoning at the same withdrawal step. Replacing them with another video's notes harms accuracy, whereas keeping the video visible alongside the model's own notes adds no significant benefit. Without additional training, LookAway nearly matches full-video thinking accuracy at 0.12-0.13 times its modeled decode cost. To shorten this initial look, we fine-tune the model on its own correct LookAway responses. Reinforcement learning then rewards correct answers while penalizing KV reads. The trained model puts the video away after a median of 66-68 tokens. Across three held-out benchmarks, it writes more tokens than an identically trained full-video model yet reads only 27-35% as many KV positions at matched accuracy.
