---
title: "On-Policy Self-Training: Data-Free Self-Improvement in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32770"
tags: ["On-Policy自训练", "自生成QA", "无监督自我提升"]
---

# On-Policy Self-Training: Data-Free Self-Improvement in Large Language Models

将on-policy自蒸馏重构为自训练框架，仅凭粗粒度主题描述自生成问答与推理示范，实现无外部监督自我提升。

[阅读原文](https://arxiv.org/abs/2610.32770)

## 内容

arXiv:2610.32770v1 Announce Type: cross
Abstract: On-policy self-distillation enables post-training foundation models without relying on stronger external teachers. However, existing approaches rely on ground-truth question-answer pairs, human-curated problem sets, or other supervised signals. In this work, we reformulate on-policy self-distillation as a self-training framework, driven by self-generated question-answer pairs and privileged reasoning demonstrations. We push supervision to the limit: guided solely by coarse, high-level topic descriptions, the model synthesizes its own curriculum of queries and privileged reasoning traces without access to any human-curated prompts or answers. We find that self-distillation on fully synthetic privileged information enables a model to improve across multiple domains while retaining its capabilities on domains it is not self-trained on. We demonstrate the generality of this framework across text and multimodal domains, achieving consistent self-improvement on standard language benchmarks and Visual Question Answering. Our findings demonstrate that foundation models possess rich latent capabilities that can be amplified without external task supervision or curated problem distributions.
