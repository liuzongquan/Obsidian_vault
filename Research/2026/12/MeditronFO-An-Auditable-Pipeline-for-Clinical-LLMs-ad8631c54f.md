---
title: "MeditronFO: An Auditable Pipeline for Clinical LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.16215"
tags: ["MeditronFO", "临床LLM", "全开放流水线"]
---

# MeditronFO: An Auditable Pipeline for Clinical LLMs

提出全开放临床LLM微调流水线，构建34万条合成QA，闭合约40%与专有模型差距。

[阅读原文](https://arxiv.org/abs/2605.16215)

## 内容

arXiv:2605.16215v3 Announce Type: replace
Abstract: Clinical decision-support LLMs are either proprietary or open-weight, without the training data and development pipelines required for end-to-end reproducibility and auditing. We investigate how much of the gap between fully-open and open-weight clinical specialists is closeable under full-openness constraints. We introduce MeditronFO (Meditron Fully Open), to our knowledge, the first fully-open pipeline for clinical LLM finetuning. The pipeline creates three new synthetic datasets (340k QA pairs) from clinician-authored adversarial vignettes, clinical practice guidelines and public medical QA, using open-weight gpt-oss-120b for rejection-sampling distillation with pass@8, with generation prompts co-authored by a panel of four clinicians. We apply the pipeline to five fully-open base models from three families and one open-weight control (Gemma-3-27B). On the average of five medical benchmarks, Apertus-70B-MeditronFO reaches 54.56\%, against 48.35\% for Apertus-70B-Instruct and 63.75\% for MedGemma-27B, closing 40\% of the gap; the Gemma-3-27B-MeditronFO control reaches 58.65\%. We also introduce AutoMOOVE, an automated open-ended clinician preference benchmark, whose judgments agree with blinded clinicians' preferences ($\kappa = 0.564$). The Gemma-3-27B-MeditronFO control is level with or ahead of MedGemma-27B on this benchmark (57.1\% win rate under a three-judge majority vote, above parity under two of three judges). We release the data, code and model weights as public artifacts.
