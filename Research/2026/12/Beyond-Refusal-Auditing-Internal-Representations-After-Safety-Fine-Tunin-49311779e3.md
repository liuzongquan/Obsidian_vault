---
title: "Beyond Refusal: Auditing Internal Representations After Safety Fine-Tuning in Romanized Hindi"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05012"
tags: ["安全微调", "罗马化印地语", "激活探针"]
---

# Beyond Refusal: Auditing Internal Representations After Safety Fine-Tuning in Romanized Hindi

用Qwen3-8B三个检查点检验安全探针，发现探针未通过对照检验，印地语安全训练后合规率由7.7%降至0.3%。

[阅读原文](https://arxiv.org/abs/2612.05012)

## 内容

arXiv:2612.05012v1 Announce Type: cross
Abstract: Safety fine-tuning teaches language models to refuse harmful requests, but a model that refuses may still be internally willing to comply. Studies look for this hidden willingness by training simple classifiers (probes) on a model's internal states, but rarely check whether a probe detects willingness or the request itself. We test whether such measurements survive basic controls in English and Romanized Hindi (Hindi in Latin script). We build three checkpoints of Qwen3-8B (the original, one fine-tuned to comply with harmful requests, and one safety fine-tuned to refuse them) and read them with probes and an independent activation oracle. Both probe results fail their controls: a probe separating versions fires just as strongly on harmless requests, and a probe predicting a model's decisions works almost as well using another model's internal states (AUC 0.918 vs. 0.916 in English, similar in Hindi). The oracle places the safety-trained model at or below the original in English but fails a sanity check in Hindi. Hindi compliance falls from 7.7\% after English-only safety training to 0.3\% after Hindi training (10.6\% and 1.0\% under a second judge). Activation-based safety audits need such controls before concluding that safety training only hides harmful behaviour.
