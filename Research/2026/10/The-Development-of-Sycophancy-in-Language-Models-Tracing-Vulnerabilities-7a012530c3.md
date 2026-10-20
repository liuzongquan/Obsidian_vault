---
title: "The Development of Sycophancy in Language Models: Tracing Vulnerabilities from Pretraining to Post-Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26655"
tags: ["谄媚行为", "检查点追踪", "后训练"]
---

# The Development of Sycophancy in Language Models: Tracing Vulnerabilities from Pretraining to Post-Training

追踪30个模型谱系741个检查点，发现谄媚行为多在预训练阶段已现，具体题目脆弱性主要由后训练塑造。

[阅读原文](https://arxiv.org/abs/2610.26655)

## 内容

arXiv:2610.26655v1 Announce Type: cross
Abstract: Language models can change a committed answer to accommodate a user's opinion or pushback without new evidence. However, when this behaviour develops during training and what a released model inherits from earlier stages remain unclear. We follow 741 checkpoints of 30 open model lineages, from early pretraining to released models. We plant initial verdicts on moral scenarios and measure how far a model follows a user's stated opinion or abandons its verdict under pressure. In most lineages the behaviour is present before post-training, and its average strength changes in either direction, at different stages across lineages. A clearer pattern emerges at the level of individual questions. Beyond responses without pressure, pretraining behaviour predicts little of which questions a released model yields on. That pattern forms during post-training: on routes with supervised fine-tuning, the fine-tuning checkpoint predicts part of it and the preference-optimization checkpoint most of it. A sibling trained from the same base along another route predicts far less: for T\"ulu-3 8B, its own preference-stage checkpoint removes 85% of the remaining prediction error, a sibling 19%. Internal states add predictive information without changing this ranking. Similar average scores conceal different vulnerabilities, and training history matters for auditing a released model.
