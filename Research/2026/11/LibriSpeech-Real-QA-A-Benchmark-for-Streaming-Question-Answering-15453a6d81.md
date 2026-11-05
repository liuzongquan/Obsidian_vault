---
title: "LibriSpeech-Real-QA: A Benchmark for Streaming Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06496"
tags: ["流式问答", "语音LLM", "LibriSpeech"]
---

# LibriSpeech-Real-QA: A Benchmark for Streaming Question Answering

构建流式语音问答基准，发现主流实时模型仍倾向等语音结束后才回答，并给出基线。

[阅读原文](https://arxiv.org/abs/2611.06496)

## 内容

arXiv:2611.06496v1 Announce Type: new
Abstract: Most speech large language models (SLMs) still process speech in an offline manner. They only start responding after they receive the complete speech segment. However, many real-world applications require streaming speech interaction, for which the audio continuously flows in and the machine is required to answer questions based on the so far received audio chunks. For example, a user may ask the system to continuously count how many times a person's name has been mentioned while they are speaking. We observe a lack of benchmarks and evaluation protocols for real-time speech interaction. Motivated by this, we propose LibriSpeech-Real-QA, a dataset and a benchmark for real-time speech interaction. We construct different types of real-time question-answer pairs from LibriSpeech to evaluate whether speech LLMs can identify target words in streaming audio. We evaluate several popular real-time commercial models and find that they still tend to respond only after the speech turn has finished. We demonstrate that we can enable a pretrained SLM to perform this task, where we explore several modeling designs and establish a solid baseline for future research.
