---
title: "Automated IEP Generation from Traditional Chinese Parent-Teacher Interviews via Corpus-Grounded Feature Diffusion"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.09603"
tags: ["IEP生成", "QLoRA", "Breeze-7B"]
---

# Automated IEP Generation from Traditional Chinese Parent-Teacher Interviews via Corpus-Grounded Feature Diffusion

用QLoRA微调7B Breeze生成特教IEP目标，BERTScore 0.779超四个云端模型零样本，可单卡离线运行。

[阅读原文](https://arxiv.org/abs/2606.09603)

## 内容

arXiv:2606.09603v2 Announce Type: replace
Abstract: Writing Individualized Education Programs (IEPs) is a heavy documentation burden for special-education teachers, and privacy rules keep student records away from cloud AI services. We ask whether a small language model that runs offline can match cloud models at turning Traditional Chinese parent-teacher interviews into structured IEP goals. We fine-tune the 7B-parameter Breeze model with QLoRA on 582 examples: 15 synthetic interviews with GPT-5.5 draft annotations reviewed and corrected by two special-education teachers, and 567 further examples generated from them. On 10 held-out synthetic interviews with expert-reviewed annotations, the fine-tuned model is closest to the experts in semantic similarity (BERTScore F1 0.779), ahead of four cloud models used zero-shot: GPT-5.4 (0.726), DeepSeek-V3.2 (0.703), Gemini-3-Flash-Preview (0.703), and Llama-4-Maverick (0.700); even the narrowest margin, over GPT-5.4, has a paired bootstrap 95% CI of 0.012 to 0.098. Without fine-tuning, the same model decoded the same way scores lowest of all (0.653, against 0.752 after fine-tuning), so the gain comes from the 582 examples. Fine-tuning also raises the share of parent quotes copied verbatim from the interview from 25% to 81% (88% in the best configuration). A second finding runs against our own design. On 55 further synthetic interviews, grammar-constrained decoding, added to guarantee valid output, lowered the share of valid outputs from 55/55 to 51/55 for this model, because on four inputs it made the output run past the token budget (exact McNemar p = 0.125, not significant at this sample size). BERTScore measures similarity to expert annotations, not the educational quality of the goals; expert rating of quality remains future work. Inference runs on a single consumer GPU, so interview data need not leave the school.
