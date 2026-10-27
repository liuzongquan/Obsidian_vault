---
title: "GPT4o-Receipt: A Dataset and Human Study for AI-Generated Document Forensics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.11442"
tags: ["GPT4o-Receipt", "文档取证", "人机对比"]
---

# GPT4o-Receipt: A Dataset and Human Study for AI-Generated Document Forensics

构建1235张AI生成与真实收据对比基准，发现人类更易察觉视觉瑕疵却检测F1低于Claude Sonnet 4。

[阅读原文](https://arxiv.org/abs/2603.11442)

## 内容

arXiv:2603.11442v3 Announce Type: replace-cross
Abstract: Can humans detect AI-generated financial documents better than machines? We present GPT4o-Receipt, a benchmark of 1,235 receipt images pairing GPT-4o-generated receipts with authentic ones from established datasets, evaluated by five state-of-the-art multimodal LLMs and a 30-annotator crowdsourced perceptual study. Our findings reveal a striking paradox: humans are better at seeing AI artifacts, yet worse at detecting AI documents. Human annotators exhibit the largest visual discrimination gap of any evaluator, yet their binary detection F1 falls well below Claude Sonnet 4 and below Gemini 2.5 Flash. This paradox resolves once the mechanism is understood: the dominant forensic signals in AI-generated receipts are arithmetic errors -- invisible to visual inspection but systematically verifiable by LLMs. Humans cannot perceive that a subtotal is incorrect; LLMs verify it in milliseconds. Beyond the human--LLM comparison, our five-model evaluation reveals dramatic performance disparities and calibration differences that render simple accuracy metrics insufficient for detector selection. GPT4o-Receipt, the evaluation framework, and all results are released publicly to support future research in AI document forensics.
