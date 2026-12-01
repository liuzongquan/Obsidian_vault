---
title: "EOV-Bench: An Evidence-Oriented Benchmark for Long-Horizon Streaming Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38004"
tags: ["EOV-Bench", "流式视频", "AsyncMemFlow"]
---

# EOV-Bench: An Evidence-Oriented Benchmark for Long-Horizon Streaming Video Understanding

发布EOV-Bench长时流式视频基准，4337问覆盖54.3小时，并提出免训练AsyncMemFlow，历史分数提升7.27点。

[阅读原文](https://arxiv.org/abs/2611.38004)

## 内容

arXiv:2611.38004v1 Announce Type: new
Abstract: Long-horizon streaming video understanding demands fine-grained perception, distant recall, multi-evidence reasoning, and current-history integration under low-latency requirements. Existing benchmarks assess these capabilities unevenly, limiting what high scores reveal about reliable long-horizon understanding. We introduce EOV-Bench, comprising 4,337 open-ended questions over 54.3 hours of video. Its evidence-first construction specifies and combines supporting observations before formulating questions, with human review checking factual correctness, answerability, and the necessity of intended evidence dependencies. Matched historical questions are evaluated in independent causal streaming runs at increasing delays of up to 32 minutes, tracking the continued usability of the same evidence. Evaluation exposes substantial limitations in historical and joint understanding. Recent raw frames favor current perception, while Historical ablations reveal the importance of detailed descriptions, structured memory organization, and effective access to retained information. These findings motivate AsyncMemFlow, a training-free framework that uses asynchronous execution to move fine-grained description and Memory Map construction off the query-response path. Richer memory is prepared in the background and accessed without waiting for ongoing updates. With local 8B models, AsyncMemFlow improves the five-delay mean Historical score by 7.27 percentage points over the strongest baseline in the main comparison, with an average online response latency of 1.31 seconds. Cross-family model and judge evaluations further support the robustness of our results.
