---
title: "Predicting Training Exposure and Response Reliability in a Small Language Model with a Two-Expert Architecture"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40760"
tags: ["双专家架构", "训练暴露预测", "Qwen3-0.6B"]
---

# Predicting Training Exposure and Response Reliability in a Small Language Model with a Two-Expert Architecture

在Qwen3-0.6B上微调合成传记，用知识与决策双专家预测训练暴露与回答可靠性，宏F1达73.86-74.56%。

[阅读原文](https://arxiv.org/abs/2611.40760)

## 内容

arXiv:2611.40760v1 Announce Type: new
Abstract: Can a language model distinguish information encountered during training from information it cannot reliably reproduce? This study investigates this question using controlled fine-tuning of Qwen3-0.6B on synthetic biographies. A Knowledge Expert constructs a question-conditioned vector and predicts whether the requested information was shown, unshown, or mixed during fine-tuning. A Decision Expert combines this vector with question and response hidden states to assess response reliability. The hidden-state two-expert configurations achieved 73.86-74.56% macro-F1, compared with 53.48% for a text-based baseline. Exposure prediction was less successful, particularly for mixed-exposure questions. Explicit model-weight input provided modest, uneven gains, while asymmetric loss changed the distribution of errors. These results provide preliminary evidence for joint exposure prediction and response assessment through auxiliary experts.
