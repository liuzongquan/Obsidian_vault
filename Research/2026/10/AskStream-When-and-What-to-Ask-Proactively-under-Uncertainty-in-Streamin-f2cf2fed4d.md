---
title: "AskStream: When and What to Ask Proactively under Uncertainty in Streaming Video Understanding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38678"
tags: ["AskStream", "流式视频", "主动提问"]
---

# AskStream: When and What to Ask Proactively under Uncertainty in Streaming Video Understanding

提出AskStream多轮基准，要求模型在视频与用户不确定性下决定等待、提问或回答，最强模型Ask-F1仅52.18%。

[阅读原文](https://arxiv.org/abs/2610.38678)

## 内容

arXiv:2610.38678v1 Announce Type: cross
Abstract: Recent advances in multimodal large language models have increased interest in interaction paradigms for video understanding. The evolution from offline to streaming and proactive interaction has gradually shifted models from passive responders toward more proactive agents that can decide when to answer. However, existing proactive paradigms typically assume that the information required to answer a query is complete, leaving models to only wait or answer. In the real world, however, information is often incomplete due to uncertainty from either the video or the user. In proactive paradigms, such uncertainty can cause the model to wait forever or generate highly hallucinatory responses. We therefore argue that proactive interaction should be redefined with a third action: ask, allowing models to actively ask for missing information. To study when and what models should ask before answering, we introduce AskStream, the first multi-turn benchmark spanning video and user uncertainty for streaming video understanding, with four task categories and eight subtasks. It contains 438 videos with 2,714 manually annotated frame-level time windows across three types: wait, ask, and answer. Across both multiple-choice and open-ended settings, even the strongest model attains only 52.18% on our proposed Ask-F1 metric, highlighting substantial limitations in proactive information seeking under uncertainty.
