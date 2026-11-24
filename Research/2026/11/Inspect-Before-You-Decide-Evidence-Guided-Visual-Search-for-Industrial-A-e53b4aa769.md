---
title: "Inspect Before You Decide: Evidence-Guided Visual Search for Industrial Anomaly Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29551"
tags: ["EVAD", "工业异常检测", "MCTS"]
---

# Inspect Before You Decide: Evidence-Guided Visual Search for Industrial Anomaly Detection

EVAD用MCTS引导MLLM主动搜索细粒度视觉证据，在多个工业异常检测任务上达SOTA。

[阅读原文](https://arxiv.org/abs/2611.29551)

## 内容

arXiv:2611.29551v1 Announce Type: new
Abstract: Recent advances in multimodal large language models (MLLMs) have demonstrated remarkable potential for industrial anomaly detection and understanding. However, reliably identifying subtle anomalies remains challenging, as existing approaches often struggle to acquire and verify fine-grained visual evidence beyond global observations. To address this challenge, we propose EVAD, an evidence-guided visual search framework that enables MLLMs to actively seek and examine diagnostically informative visual evidence for reliable anomaly reasoning. Specifically, EVAD begins with a global visual assessment to identify potentially anomalous regions for further inspection. Building upon this observation, we introduce a Monte Carlo Tree Search (MCTS)-guided exploration strategy that progressively acquires visual evidence through two complementary operations: semantic refinement for fine-grained inspection and spatial expansion for contextual verification. The acquired evidence is subsequently evaluated and integrated to support more informed and reliable anomaly decisions. Extensive experiments across multiple industrial anomaly detection tasks demonstrate that EVAD achieves state-of-the-art performance in most evaluated settings, highlighting the effectiveness of active evidence exploration for fine-grained anomaly understanding and reasoning. The code will be publicly available upon publication.
