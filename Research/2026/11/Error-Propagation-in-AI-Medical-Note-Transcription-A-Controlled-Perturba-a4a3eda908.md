---
title: "Error Propagation in AI Medical Note Transcription: A Controlled Perturbation Study"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36616"
tags: ["医疗转写", "用药错误", "Llama与Qwen"]
---

# Error Propagation in AI Medical Note Transcription: A Controlled Perturbation Study

向7256条真实用药记录逐一注入七类错误，发现药名替换与十倍剂量错误在cTAKES、Med7、Llama与Qwen中98.6%-100%被传播至下游。

[阅读原文](https://arxiv.org/abs/2611.36616)

## 内容

arXiv:2611.36616v1 Announce Type: new
Abstract: Medical note transcription converts medical conversations or notes into structured fields, such as drug names, doses, and frequencies. Tools like cTAKES, Med7, and systems based on large language models (LLMs) are used for this task to reduce labor costs and increase throughput. In practice, the input to these systems may contain errors, for example from speech recognition. How do existing AI-based transcription systems handle such errors? Do they detect them, correct them, or propagate them downstream? This paper addresses these questions with a controlled perturbation study. Seven classes of documented medication errors are introduced, one at a time, into 7,256 medication entries from 555 MIMIC-IV discharge summaries, and the behavior of a dictionary-based system (cTAKES), a supervised tagger (Med7), and two open-weight language models (Llama and Qwen) is compared across eight configurations. The errors are a drug-name substitution, a tenfold dose error, two frequency misreadings, and the deletion of a dose, a frequency, or a route. For each edited entry, the output from the perturbed section is compared with the output from the unperturbed section. An error is masked when the two outputs agree and propagated when they differ. We found that drug-name substitutions and tenfold dose errors propagate in 98.6%-100% of cases across all configurations. Deleted doses, frequencies, or routes are masked primarily through information redundancy or default-value assignment rather than error detection. Configurations that process entire medication entries, including language models, recover more deleted values but may introduce cross-field misassignments and run-to-run variability under concurrent inference. These findings demonstrate that medication extraction alone cannot reliably safeguard against errors in clinical notes, highlighting the need for independent reference-based error detection.
