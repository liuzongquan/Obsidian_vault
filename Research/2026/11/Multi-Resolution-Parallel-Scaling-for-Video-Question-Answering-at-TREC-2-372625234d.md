---
title: "Multi-Resolution Parallel Scaling for Video Question Answering at TREC 2026"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37299"
tags: ["并行缩放", "视频问答", "多分辨率"]
---

# Multi-Resolution Parallel Scaling for Video Question Answering at TREC 2026

提出面向视频问答的多分辨率并行缩放方法，用不同时空分辨率并行生成并融合logits。

[阅读原文](https://arxiv.org/abs/2611.37299)

## 内容

arXiv:2611.37299v1 Announce Type: new
Abstract: Parallel inference-time scaling refers to a group of large language model (LLM) scaling techniques that increase inference-time compute via multiple parallel generations. In this paper, we present a novel parallel scaling approach for Video LLMs with reasoning, developed for the CERTH-ITI participation in the TREC 2026 Video Question Answering (VQA) track. We address both multiple-choice (MC) and open-ended answer generation (AG) video QA tasks, which require spatio-temporal reasoning and audio-visual understanding. In contrast to prior work that uses a fixed spatio-temporal resolution across all parallel generation streams, our proposed approach observes the input video under varying spatio-temporal resolutions to capture complementary aspects of the input signal. Information is shared between the $P$ parallel streams by averaging the logits at each decoding step. Motivated by self-consistency decoding, we perform up to $D$ sequential generation attempts, each conditioned on $P$ jointly processed streams, and rank the accepted answers by frequency. For the AG task, we perform training-free adaptation via few-shot prompting by independently sampling examples for each stream and generation attempt, further increasing the diversity of the parallel generations. We report and analyze the results of 4 AG and 5 MC runs submitted to TREC 2026, observing performance gains for the main two-stream parallel configurations over the single-stream Chain-of-Thought baselines. Finally, we report approximate run durations and recorded generation times per submitted answer, observing a modest latency impact when scaling to $P=2$ parallel generations.
