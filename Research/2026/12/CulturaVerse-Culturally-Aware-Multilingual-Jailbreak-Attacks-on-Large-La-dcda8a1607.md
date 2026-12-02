---
title: "CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01116"
tags: ["越狱攻击", "多语言安全", "文化隐喻"]
---

# CulturaVerse: Culturally-Aware Multilingual Jailbreak Attacks on Large Language Models

提出文化隐喻多语言越狱框架，在印度语言上使Gemma3等模型攻击成功率超93%。

[阅读原文](https://arxiv.org/abs/2612.01116)

## 内容

arXiv:2612.01116v1 Announce Type: new
Abstract: Large language models (LLMs) are aligned through instruction tuning, preference optimization, and other post-training techniques intended to align their behavior with human values and safety policies. These techniques aim to make models refuse requests for harmful content. However, aligned LLMs still remain vulnerable to jailbreak attacks that preserve harmful intent while altering the surface form of a request. While prior work has examined multilingual jailbreaks, most approaches rely on translated prompts or generic stylistic obfuscation, and overlook harmful intent expressed through culturally grounded figurative language. In this work, we introduce CulturaVerse, the first multilingual attack framework to evaluate robustness of LLM safety alignment using culturally grounded figurative transformations across Indian languages. CulturaVerse transforms harmful queries using language-specific cultural references, symbolism, and figurative expression across English, Bengali, Hindi, Marathi, Punjabi, and Urdu. We evaluate 12 open-source and one proprietary LLMs under a black-box single-turn setting. Our experiments demonstrate that CulturaVerse significantly weaken the safety alignment across models and languages. Large models such as Gemma3-27B and Gemini2.0-Flash frequently achieve more than 93% Attack Success Rates (ASR) on average with very low refusal behavior, while models focused on Indian languages such as Krutrim-1 and Sarvam-M also exhibit substantial vulnerabilities across Indian languages
