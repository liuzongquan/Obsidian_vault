---
title: "Changing the Script Is Not Recovering the Answer: Donor-Content Controls for Multilingual OCR-VQA"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39588"
tags: ["OCR-VQA", "多语言", "激活修补"]
---

# Changing the Script Is Not Recovering the Answer: Donor-Content Controls for Multilingual OCR-VQA

用激活修补与供体内容控制发现，改变输出文字与恢复答案信息是两种不同效应，需做供体内容对照。

[阅读原文](https://arxiv.org/abs/2611.39588)

## 内容

arXiv:2611.39588v1 Announce Type: new
Abstract: Multilingual vision-language models (VLMs) show large performance gaps in OCR-based visual question answering, raising questions about why they fail on languages such as Thai and Hindi. One possible explanation is language commitment: models may hold useful answer information but fail to express it in the target language. If so, shifting the model's language state might recover some failed answers. Activation patching can alter output-language behavior by replacing hidden states, but the English donor may also introduce answer content, making apparent recovery difficult to interpret. We therefore ask whether hidden-state interventions recover previously failed answers and how donor content affects that recovery. Using three frozen VLMs, parallel rendered-XQuAD passages, and real Thai images, we examine output scripts, LogitLens signals, aligned and shuffled donor patching, and mean-difference steering with random-direction controls. Aligned patching produces English-gold matches on 15-43% of baseline Thai failures, but shuffled donors reduce these matches to 4.4-5.3% (none under exact matching) while preserving substantial script changes. Held-out steering yields modest recovery above random controls, ranging from 4.5 to 8.3 percentage points across Thai and Hindi (1.0-6.0 under exact matching). Script control also transfers to real Thai images without demonstrating improved answer accuracy. These findings show that changing output language and recovering recipient answer information are distinct effects, highlighting the need for donor-content controls when interpreting hidden-state interventions.
