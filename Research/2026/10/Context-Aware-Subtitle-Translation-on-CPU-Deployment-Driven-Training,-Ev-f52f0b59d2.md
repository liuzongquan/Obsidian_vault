---
title: "Context-Aware Subtitle Translation on CPU: Deployment-Driven Training, Evaluation, and Latency Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.09957"
tags: ["字幕翻译", "CPU推理", "闲置预填充"]
---

# Context-Aware Subtitle Translation on CPU: Deployment-Driven Training, Evaluation, and Latency Design

为浏览器扩展训练0.6B/1.7B字幕翻译模型，闲置预填充将CPU端到端延迟降低31%并控制在500ms内。

[阅读原文](https://arxiv.org/abs/2607.09957)

## 内容

arXiv:2607.09957v3 Announce Type: replace-cross
Abstract: We study English-to-Traditional-Chinese (Taiwan) subtitle translation for a free browser extension, where the model must run on the viewer's CPU in about 500 ms per subtitle. We train two models built on the LMT-60 base models, Sotto-1.7B and the deployed Sotto-0.6B, with a task-specific vocabulary, continued pretraining, supervised fine-tuning, weight interpolation, logit distillation and on-policy preference optimization. Because reference translations of subtitles are unreliable, we evaluate by pairwise comparison against one fixed baseline, Google Translate, with each pair judged in both orders by a panel of two LLM judges. On 1,820 held-out subtitles, Sotto-1.7B has a win rate of 0.576 against the baseline and wins head-to-head against four open translation models, and is slightly below a 27B model. We split latency into prefill and decoding: idle-time prefill, which prefills the known part of the prompt while waiting for the next subtitle, cuts mean end-to-end latency by 31% on a CPU, and the task-specific vocabulary encodes the same Chinese text in 28% fewer tokens. The deployed model stays within 500 ms for every subtitle in our latency test. The code is available at https://github.com/aiden1020/localsubs .
