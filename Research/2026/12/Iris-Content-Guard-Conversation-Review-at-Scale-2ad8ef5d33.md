---
title: "Iris Content Guard: Conversation Review at Scale"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36611"
tags: ["Iris安全分类器", "14类危害", "开源权重"]
---

# Iris Content Guard: Conversation Review at Scale

开源14类危害安全分类器ICG（28.7B总参、3.2B激活），请求与回复F1达88.8/89.0且算力消耗低2-14倍。

[阅读原文](https://arxiv.org/abs/2611.36611)

## 内容

arXiv:2611.36611v2 Announce Type: replace-cross
Abstract: Teams that review logged conversations between users and AI assistants need a classifier that catches policy violations without flooding reviewers with safe content, at a cost low enough to run over large volumes of logs. We introduce Iris Content Guard (ICG), an open-weight safety classifier that scores user requests and assistant responses across 14 harm categories in a single forward pass, reading no policy prompt and generating no text. We built ICG by pruning an in-house mixture-of-experts language model to 18 layers (28.7B total parameters, 3.2B active per token) and fine-tuning it on labeled conversations and soft targets distilled from a larger teacher model. Because ICG outputs continuous scores rather than written verdicts, teams can set a threshold to match their false-positive budget. On our Iris Safety Evaluations (ISE) benchmark, ICG achieves higher F1 than all seven open safeguard and general-purpose models we tested, reaching 88.8% on requests and 89.0% on responses while using about 2 to 14 times less compute per item. When each model may flag at most 5% of safe items, ICG catches 78.6% of harmful requests and 93.2% of harmful responses, ahead of 66.1% and 65.7% for the next best models; prompted reasoning models drop sharply under this limit because their verdict probabilities cluster near 0 or 1. Across ten public safety benchmarks filtered for agreement with our policy, ICG leads all specialized classifiers and matches much larger reasoning models at a fraction of their compute. We release ICG's weights under the Apache 2.0 license.
