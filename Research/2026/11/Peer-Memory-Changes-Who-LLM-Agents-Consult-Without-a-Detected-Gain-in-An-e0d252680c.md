---
title: "Peer Memory Changes Who LLM Agents Consult Without a Detected Gain in Answer Accuracy"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09990"
tags: ["PeerMem", "多智能体", "同伴记忆"]
---

# Peer Memory Changes Who LLM Agents Consult Without a Detected Gain in Answer Accuracy

论文用PeerMem复用LinUCB状态研究同伴记忆，发现暖记忆改变智能体咨询对象并降低事后遗憾，但最终F1差异不确定。

[阅读原文](https://arxiv.org/abs/2611.09990)

## 内容

arXiv:2611.09990v1 Announce Type: cross
Abstract: Multi-agent LLM systems often reuse the same agents across tasks, creating an opportunity to draw on past interactions when deciding whom to consult. We study this form of memory with PeerMem, which saves MACE's LinUCB state and reuses it when the same agents return. Using six agents, a fixed set of 80 HotpotQA questions, and 12 paired lineages per model, we compare cold, warm, and shuffled initialization in an answer-exchange protocol with reference-answer feedback. Under stable evidence access, warm memory lowers pooled hindsight regret and increases consultation of other evidence holders on Qwen3-32B and Gemma-4-31B-it, while final token F1 differences remain uncertain. Qwen interaction traces further show that warm agents more often encounter peer answers that score above their own prior answers. We extend the evaluation to Qwen3.5-9B using freshly learned memory to compare warm and cold initialization under reassigned and paired stable roles. The primary changed-minus-stable final-F1 interaction is -1.38 points, with a 95% interval of [-3.50,+0.73]. Together, these experiments trace the effects of peer memory through consultation, answer revision, and final task performance.
