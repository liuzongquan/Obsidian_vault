---
title: "Typhoon ASR Edge: A 33M-Parameter Thai Speech Recognition Model with Decode-Time Keyword Boosting"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39339"
tags: ["Typhoon ASR Edge", "泰语ASR", "关键词增强"]
---

# Typhoon ASR Edge: A 33M-Parameter Thai Speech Recognition Model with Decode-Time Keyword Boosting

发布33M参数泰语语音识别模型与解码期关键词增强，实体召回率由32.7%升至87.8%，并提供Rust推理引擎。

[阅读原文](https://arxiv.org/abs/2611.39339)

## 内容

arXiv:2611.39339v1 Announce Type: new
Abstract: While open-weight Thai automatic speech recognition (ASR) has achieved strong general accuracy, the most accurate models require GPUs for real-time or high-concurrency use and fail on domain-specific named entities, such as product names, personal names, and rare words. In addition, Thai is written without spaces between words and permits multiple accepted spellings across Thai and Latin scripts, which prevents standard whitespace-based word spotting from being applied directly. We present Typhoon ASR Edge, a 33M-parameter FastConformer transducer with an auxiliary connectionist temporal classification (CTC) head, along with Typhoon Keyword Boosting, which spots listed keywords on the CTC posteriors, verifies each candidate under both heads, and rewrites only the verified spans of the transcript at decode time. Despite having only 33M parameters, Typhoon ASR Edge provides character error rates (CER) comparable to 115M- to 0.6B-parameter open-weight models on general Thai benchmarks. With a keyword list, Typhoon Keyword Boosting raises entity recall from 32.7% to 87.8%, within three percentage points of the strongest proprietary cloud service. Furthermore, a Rust inference engine runs both acoustic inference and keyword boosting with high throughput and low latency on x86-64 CPUs with Intel AMX, with support for other CPU architectures. The model weights, Typhoon Keyword Boosting, and the Rust inference engine are publicly released.
