---
title: "Ask, Don't Guess: Targeted Clarification for Speech Recognition Errors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24809"
tags: ["ASR纠错", "澄清提问", "WER降低"]
---

# Ask, Don't Guess: Targeted Clarification for Speech Recognition Errors

提出在线ASR错误区间定位与定向重说机制，在70%精度下召回更高，WER相对降低最多24%。

[阅读原文](https://arxiv.org/abs/2610.24809)

## 内容

arXiv:2610.24809v1 Announce Type: new
Abstract: Speech recognition in real time in far-field conversational settings still incurs significant errors. Identifying potential error spans during streaming ASR permits a recourse mechanism where the speaker can be asked to repeat the affected content under cleaner acoustic conditions. We propose \sysname, a new framework for online error localization, that identifies spans likely to benefit from this intervention. Our supervision uses clean audio to estimate how the recognizer's output might change under improved acoustic conditions. We probabilistically align noisy and clean decodes using a pair-HMM to obtain soft supervision. These soft targets train a counterfactual gain scorer by combining a suite of acoustic and language features to produce token-level scores, that are further grouped into spans for targeted recourse. An LLM uses the ASR transcript of the repetition to revise only the selected span. At a precision of $70\%$, \sysname achieves the highest recall by identifying up to 52\% more erroneous tokens compared to the strongest baseline. Targeted repetition yields relative WER reductions of up to 24\% under a budget that accounts for both interruption frequency and the lengths of re-uttered spans.
