---
title: "FLIPS: Instance-Fingerprinting for LLMs via Pseudo-random Sequences"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.03330"
tags: ["FLIPS", "实例指纹", "LLM监管"]
---

# FLIPS: Instance-Fingerprinting for LLMs via Pseudo-random Sequences

提出FLIPS实例级指纹，用伪随机序列区分同一LLM的不同部署配置，32次查询准确率77%。

[阅读原文](https://arxiv.org/abs/2606.03330)

## 内容

arXiv:2606.03330v2 Announce Type: replace-cross
Abstract: Literature reveals that a Large Language Model's (LLM) behavior is not only conditioned by its original weights but also its instance-level parameters, such as instructional prompt, sampling configuration or quantization. A model that generates safe outputs under one configuration may produce toxic content under another. However, current LLM identification techniques (such as fingerprinting) focus on intellectual property protection, and their design favors robustness to changes in these instance-level parameters. This poses a critical challenge for AI regulation in which compliance assessments target actual deployed behaviors, not model provenance. In this paper, we introduce instance-level fingerprinting, a regulator-oriented paradigm that distinguishes configurations of the same LLM. Our method, FLIPS, exploits biases in generated binary random sequences. On a benchmark of 237 model instances, it identifies the instance with 77% accuracy from 32 queries to the target, against at most 33% for the adapted LLMmap baseline. Recognizing that a target is unseen, also called open-set challenge, is much harder. When 10% of instances are unseen, FLIPS realises a recall of 41% on the unseen instances, at a precision of 23%, i.e. more than twice better than random. Closed-set instance fingerprinting is thus practical with a few dozen queries, whereas the open-set setting remains an open problem. Code available at https://github.com/GurvanR/FLIPS-LLM-Instance-Fingerprinting.
