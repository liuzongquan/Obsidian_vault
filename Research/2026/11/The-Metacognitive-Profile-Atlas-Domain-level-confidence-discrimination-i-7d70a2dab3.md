---
title: "The Metacognitive Profile Atlas: Domain-level confidence discrimination in 33 frontier LLMs on MMLU"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06673"
tags: ["MMLU", "置信度校准", "33个模型"]
---

# The Metacognitive Profile Atlas: Domain-level confidence discrimination in 33 frontier LLMs on MMLU

发布33个前沿LLM在1500道MMLU题上的作答加口头置信度数据，应用类题目置信判别最佳。

[阅读原文](https://arxiv.org/abs/2605.06673)

## 内容

arXiv:2605.06673v2 Announce Type: replace
Abstract: We release the Metacognitive Profile Atlas, a corpus of answer-plus-verbalized-confidence data from 33 frontier LLMs on 1,500 MMLU items stratified into six subject-group bins (46,157 scored observations after excluding parser-supplied values). The data allow Type-2 AUROC, the degree to which confidence discriminates correct from incorrect answers, to be decomposed by domain. The reliable finding is a population-level ordering on MMLU. Confidence discriminates best on Applied/Professional items (mean AUROC .750; ranked first in 100% of bootstrap resamples) and worst on Formal Reasoning and Natural Science (bottom two in 93% and 92%; Friedman chi^2(5) = 28.26, p < .0001). After Holm correction Applied exceeds Formal, Science, Social and Humanities; no other pair survives, including Applied versus Factual. The ordering holds when imprecise cells are excluded or down-weighted. Per-model six-domain profiles are not reliable (median split-half r = .16) and are released for exploration only; the six bins are a pragmatic grouping, not a latent construct. Within-family similarity of profile shape is significant overall, but after multiplicity correction only Anthropic is individually supported. Paired-item analysis separates genuine monitoring gains (Opus 4.1 to 4.5 and 4.7) from error removal (Gemma 3 27B to Gemma 4 31B). Models whose binary-probe confidence failed or could not be certified on a separate battery discriminate well under verbalized confidence, and three Gemma 3 models show the reverse pattern. This version incorporates revisions committed during peer review, corrects descriptions of external validity-screen results, and excludes 980 parser-imputed confidence values for GPT-oss-120B, whose v1 profile was an artefact of them.
