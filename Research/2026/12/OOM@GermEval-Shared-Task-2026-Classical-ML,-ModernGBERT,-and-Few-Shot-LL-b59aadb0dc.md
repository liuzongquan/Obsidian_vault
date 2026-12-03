---
title: "OOM@GermEval Shared Task 2026: Classical ML, ModernGBERT, and Few-Shot LLMs for German Offensive Language Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04010"
tags: ["GermEval 2026", "ModernGBERT", "德语攻击性检测"]
---

# OOM@GermEval Shared Task 2026: Classical ML, ModernGBERT, and Few-Shot LLMs for German Offensive Language Detection

论文提交GermEval 2026有害内容检测四项子任务，微调ModernGBERT-134M在三个子任务取得最高macro-F1。

[阅读原文](https://arxiv.org/abs/2612.04010)

## 内容

arXiv:2612.04010v1 Announce Type: new
Abstract: Detecting harmful content in social media is crucial for maintaining safe online spaces but remains challenging due to the nuanced nature of abusive language. This paper describes our submission to the GermEval 2026 Shared Task on Harmful Content Detection in Social Media, addressing all four subtasks. We explore and compare three approaches: classical machine learning classifiers, the modern transformer-based model ModernGBERT-134M, and a large language model approach using Qwen2.5-14B in a few-shot prompting setup. Additionally, we evaluate an ensemble utilizing a majority vote of all three methods. Our results show that the fine-tuned ModernGBERT appears to consistently perform better than the other standalone approaches, achieving the highest macro f1 scores in C2A ($0.8436$), DBO ($0.5975$) and DEF ($0.7467$). While the few-shot large language model (LLM) approach lags behind, the majority vote ensemble successfully improves robustness on the most challenging subtask, Violence Detection, reaching an f1 score of $0.3831$. Our findings highlight the continued competitiveness of domain-specific fine-tuned transformers over broader few-shot LLMs for highly specialized German text classification.
