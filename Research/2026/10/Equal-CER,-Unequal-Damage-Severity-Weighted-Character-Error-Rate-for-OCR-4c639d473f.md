---
title: "Equal CER, Unequal Damage: Severity-Weighted Character Error Rate for OCR"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20461"
tags: ["semCER", "OCR评测", "严重度加权"]
---

# Equal CER, Unequal Damage: Severity-Weighted Character Error Rate for OCR

提出严重度加权字符错误率semCER，用LLM评委为字素编辑赋权，跨16种语言发布6100万条评分编辑。

[阅读原文](https://arxiv.org/abs/2610.20461)

## 内容

arXiv:2610.20461v1 Announce Type: new
Abstract: Character Error Rate (CER), the standard metric for OCR and vision-language models (VLMs), charges a typo as much as a wrong name. We introduce semCER, which keeps CER's alignment and denominator and charges each grapheme edit a severity from an LLM judge, with no word segmentation. Normalized CER keeps the score of a whole transcription, where it tracks readers as well as semCER or better, and semCER breaks that score down into named edits. The charges track readers' ratings edit by edit in English, Vietnamese, and Chinese and put the edits readers rate most severe near the top of a sorted list. On pairs drawn where CER and semCER disagreed, readers side with semCER more often than with normalized CER in English and Chinese, and equally often in Vietnamese. Across 16 languages, the judge charges a wrong diacritic or tone mark almost nothing in Spanish but nearly a wrong letter's severity in Telugu. Where we can count real words, a general VLM's wrong letter forms one far above chance while a classical pipeline's stays near it. We release the 61 million judged edits, the aggregated reader ratings, and the distilled scorer at https://github.com/nguyenx2t/semcer.
