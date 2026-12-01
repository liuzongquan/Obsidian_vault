---
title: "Does an LLM Need the Citation Sentence? A Field-Ablation Study of Zero- and Few-Shot Citation Intent Classification"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39517"
tags: ["引用意图分类", "字段消融", "零样本"]
---

# Does an LLM Need the Citation Sentence? A Field-Ablation Study of Zero- and Few-Shot Citation Intent Classification

对8个开源模型做字段消融实验，发现去掉引用句一律有害，推理模式模型无精度收益且延迟高22-653倍。

[阅读原文](https://arxiv.org/abs/2611.39517)

## 内容

arXiv:2611.39517v1 Announce Type: cross
Abstract: Citation intent classification, labeling why a paper cites another, is usually solved by fine-tuning an encoder on the inline citation sentence. We ask what a zero- or few-shot large language model (LLM) actually needs to perform this task, and what prompting costs relative to supervised classification. Eight open-weight LLMs (8B--20B parameters) are evaluated on ACL-ARC (six classes) and SciCite (three classes) under a field-ablation design: four prompt-content variants (citation sentence only; sentence plus abstracts and author lists; abstracts only; author lists only), two prompt styles, and zero- to six-shot conditions, scored on a fixed comparable sample of 92 ACL-ARC and 1,466 SciCite test rows with paired bootstrap tests (10,000 resamples). Withholding the citation sentence is uniformly damaging: in all eight models on both datasets the better text-based variant beats the better metadata-only variant, and author lists alone reach only 0.09--0.35 macro-F1. Appending metadata to the sentence helps inconsistently and significantly hurts on SciCite at three-shot. A prompt with explicit label definitions significantly improves three-shot SciCite macro-F1 ($+0.095$ and $+0.028$ for the two models tested). Reasoning-mode models gain no accuracy and cost 22--653$\times$ the per-request latency of direct-answer models. Fine-tuned SciBERT and SPECTER classifiers (0.70 and 0.85 macro-F1 versus 0.62 and 0.76 for the best prompt) beat every prompted configuration; frozen-encoder baselines do not reliably do so. Metadata-only accuracy does not track the cited paper's citation count (Spearman $|\rho|\le0.04$), giving no evidence of an author-fame memorization shortcut. The results argue against metadata-only pipelines and reasoning-oriented models for this task, and cast prompting as a fallback when no labeled data exists.
