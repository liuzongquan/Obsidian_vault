---
title: "WINE: Why Information Needs Evidence?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40632"
tags: ["WINE", "VLM级联", "答案充分性"]
---

# WINE: Why Information Needs Evidence?

提出WINE，用答案充分性协调VLM观察、局部回答与升级，减少55.5%调用并保持精度。

[阅读原文](https://arxiv.org/abs/2611.40632)

## 内容

arXiv:2611.40632v1 Announce Type: new
Abstract: Useful perception depends on whether unresolved evidence can affect the answer. We propose WINE, a structured vision-language model (VLM) cascade that uses answer sufficiency to coordinate observation, local answering, and escalation. Given supplied scene structure and a question program, supervised small-VLM heads produce attribute candidates; unread attributes retain full domains. A shared execution trace checks answer agreement and ranks reads by intermediate ambiguity, permitting local answers from partial perception without separate correctness gate training. Local correctness requires correct structure, a faithful defined program, and truth-containing evidence. On supported GQA questions, WINE achieves 78.29% accuracy with 55.50% fewer calls than image-and-question-only 8B inference. At matched 8B usage, it outperforms both tested attribute- and answer-confidence gates. Across three backbones, intermediate-state selection improves CLEVR accuracy over final-answer-set selection under half-scene attribute-read caps with shared perception, execution, and stopping. A single-GPU live GQA comparison also shows lower mean latency and calculated model FLOPs relative to 8B alone.
