---
title: "SP-DocReader: Difference-Aware Self-Play for Precise Document OCR"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11148"
tags: ["SP-DocReader", "文档OCR", "自博弈"]
---

# SP-DocReader: Difference-Aware Self-Play for Precise Document OCR

提出SP-DocReader自博弈OCR框架，用差异掩码与聚焦保真损失，在Qwen3-VL-4B上字符错误率降约54%。

[阅读原文](https://arxiv.org/abs/2610.11148)

## 内容

arXiv:2610.11148v1 Announce Type: cross
Abstract: Accurate page transcription remains difficult for vision language models under limited input and training budgets. We present SP-DocReader, a self-play framework for optical character recognition (OCR) that targets residual errors after supervised fine-tuning. Reading Discrepancy Masking aligns reference and generated model tokens through a longest common subsequence, then scores unmatched positions with their full conditioning prefixes. Focused Fidelity Loss adds direct negative log-likelihood supervision at unmatched ground-truth positions. Only the OCR module is trained, while the backbone remains frozen. We derive the combined gradient to distinguish relative score optimization from direct supervision. Compared with SFT-2, SP-DR-3 reduces Vary-600K character error rate on both backbones. On Qwen3-VL-4B, it reduces character error rate by approximately 54 percent and improves DocVQA Average Normalized Levenshtein Similarity (ANLS) by 3.7 points. These results show the value of focusing self-play training on the discrepancies that remain after supervised fine-tuning.
