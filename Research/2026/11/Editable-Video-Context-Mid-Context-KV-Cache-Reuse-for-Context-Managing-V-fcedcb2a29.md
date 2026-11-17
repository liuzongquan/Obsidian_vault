---
title: "Editable Video Context: Mid-Context KV-Cache Reuse for Context-Managing Video LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18718"
tags: ["KV缓存复用", "M-RoPE", "视频LLM"]
---

# Editable Video Context: Mid-Context KV-Cache Reuse for Context-Managing Video LLMs

将可编辑上下文与后缀缓存复用扩展到视频LLM，通过旋转M-RoPE键复用未删段缓存降低重建延迟。

[阅读原文](https://arxiv.org/abs/2611.18718)

## 内容

arXiv:2611.18718v1 Announce Type: new
Abstract: Context Language Models let a model edit its own context, while Suffix Cache Reuse makes edits to text efficient by adjusting the positions of cached keys for surviving tokens. We extend these ideas to video language models with multimodal rotary position embeddings (M-RoPE). We represent a long video as timestamped segments. After viewing a sparsely sampled version, the model selects segments for decoding at 4x the frame rate, and the remaining segments are removed from its context. Our rebuild method reuses the KV cache of surviving segments by rotating their keys with a single offset shared by the temporal, height, and width components of Qwen2.5-VL's M-RoPE. A content-hashed cache also avoids repeating vision-encoder computation for those segments. In preliminary experiments with Qwen2.5-VL-7B on synthetic needle-in-a-video-haystack questions over public-domain films, the method reduces prefill tokens and end-to-end rebuild latency relative to full recomputation while usually producing the same answer. Densifying the segment containing the answer improves accuracy when that segment is known. When the model selects segments itself, accuracy does not improve: it rarely identifies a needle that was absent from the sparse sample. We release the code, raw logs, and scripts used to reproduce the paper's results.
