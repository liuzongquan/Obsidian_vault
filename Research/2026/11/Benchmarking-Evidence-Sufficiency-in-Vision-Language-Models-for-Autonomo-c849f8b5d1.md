---
title: "Benchmarking Evidence Sufficiency in Vision-Language Models for Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32964"
tags: ["DriveAnswer", "证据充分性", "自动驾驶VLM"]
---

# Benchmarking Evidence Sufficiency in Vision-Language Models for Autonomous Driving

提出DriveAnswer基准，用强弱证据配对评估驾驶VLM的证据充分性与拒答能力，最强零样本仅21.55%联合达标。

[阅读原文](https://arxiv.org/abs/2611.32964)

## 内容

arXiv:2611.32964v1 Announce Type: cross
Abstract: Reliable driving VLMs must do more than answer correctly or localize relevant scene actors: they must determine whether the available visual evidence is sufficient to support an answer. Existing evaluations largely treat grounding and answerability as separate measurements, making it difficult to distinguish well-supported predictions from those localized to relevant but insufficient evidence. We introduce DriveAnswer, a benchmark of 20,151 questions across seven reasoning families, that operationalizes this distinction using matched strong- and weak-evidence configurations. Each pair preserves the underlying scene fact and semantic answer while changing whether the observations support answering, making abstention the appropriate response under weak evidence. On the six-family evaluation, the strongest zero-shot baseline reaches 67.31% strong-evidence accuracy, yet only 21.55% of matched questions satisfy both answer-abstain behavior and complete grounding. With controlled adaptation, Gemma-4-12B reaches 63.29% on this joint capability, nearly tripling its zero-shot performance. Qwen3-VL-8B exhibits the same broad improvement in evidence-sensitive answering and grounding. These results show that semantic correctness, evidence sufficiency, and grounding are distinct capabilities that should be evaluated jointly.
