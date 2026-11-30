---
title: "What Is in a WER? Reproducible Evaluation of Whisper for Sudanese Arabic"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35185"
tags: ["Whisper", "苏丹阿拉伯语", "WER评测"]
---

# What Is in a WER? Reproducible Evaluation of Whisper for Sudanese Arabic

以完整规范化与解码协议复评Whisper在苏丹阿拉伯语上的表现，发现正字法规范化可降低10.8-12.7点跨语料WER，并指出常用语料镜像存在音文错配。

[阅读原文](https://arxiv.org/abs/2611.35185)

## 内容

arXiv:2611.35185v1 Announce Type: new
Abstract: Published word error rates (WER) for dialectal Arabic speech recognition are hard to compare, because text normalisation, decoding settings and data splits often go unreported. For practitioners who choose a model for real users, this matters. We re-evaluate Whisper on Sudanese Arabic with a fully specified protocol. (1) An independent run of a public fine-tuned checkpoint reproduces its reported score (67.38 vs. 67.7 WER). (2) Arabic orthographic normalisation (alef, ya, ta marbuta and the conjunction wa) lowers cross-corpus WER by 10.8-12.7 points for models fine-tuned on the open Sudanese corpus, against 4.9-7.1 points for zero-shot models. Much of the apparent cross-corpus error is spelling convention, not recognition. (3) Zero-shot Whisper large-v3 matches the fine-tuned small model on WER, though not on CER. (4) On a new speaker-disjoint split, LoRA adaptation helps unseen speakers of the same corpus but brings no significant gain on a second Sudanese test set. (5) A widely used mirror of the corpus pairs audio with the wrong transcripts: only 85 of 3,547 rows are aligned. We release the split, the normaliser, the scoring code and an alignment checker, and we turn these findings into an evaluation checklist for low-resource dialect ASR.
