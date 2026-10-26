---
title: "Residual Expert Routing for Text-Only Domain Adaptation of Factorized Transducer ASR"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32637"
tags: ["Transducer", "域适应", "残差路由"]
---

# Residual Expert Routing for Text-Only Domain Adaptation of Factorized Transducer ASR

提出保守残差路由，在因子化Transducer的文本域适应中保留目标域收益且不损源域。

[阅读原文](https://arxiv.org/abs/2610.32637)

## 内容

arXiv:2610.32637v1 Announce Type: new
Abstract: Fine-tuning the non-blank predictor of a factorized transducer on target-domain text improves recognition on that domain but degrades performance on the source domain. A single interpolation weight between base and adapted predictors cannot resolve this: the adapted predictor helps at some prefixes and hurts at others, often within one utterance. We propose conservative residual routing: the adapted predictor becomes a residual correction to the base, and a 16k-parameter gate decides at each prefix how much of it to admit. Closing the gate reproduces the base exactly. On a 40-hour conversational corpus, routing retains essentially all of the text-only gain on two held-out domains (19.89 to 16.74, 20.91 to 16.21 WER) while leaving source-domain WER unchanged (12.90 to 12.93); the adapted predictor alone costs 1.08 WER. Routing needs no per-domain tuning on target-domain audio. Analysis reveals the gate does not behave as a simple domain-level switch: it modulates intervention through the disagreement between the two predictors, suppressing it in-domain and amplifying it out-of-domain.
