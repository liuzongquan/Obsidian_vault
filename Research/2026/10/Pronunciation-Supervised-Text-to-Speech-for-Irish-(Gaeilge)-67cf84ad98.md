---
title: "Pronunciation-Supervised Text-to-Speech for Irish (Gaeilge)"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38384"
tags: ["Qwen3-TTS", "爱尔兰语", "发音词典"]
---

# Pronunciation-Supervised Text-to-Speech for Irish (Gaeilge)

用Wiktionary发音词典训练音素批评器做拒绝微调，Qwen3-TTS爱尔兰语CER降至0.159。

[阅读原文](https://arxiv.org/abs/2610.38384)

## 内容

arXiv:2610.38384v1 Announce Type: new
Abstract: Speech technology for Irish must be built from very little transcribed speech, yet the language's pronunciation is thoroughly documented in dictionaries and dialect descriptions. We ask whether that documentation can supervise the adaptation of a large pretrained text-to-speech model to a language it was never trained on. We adapt Qwen3-TTS to Irish using 12.8 hours of crowdsourced Common Voice speech, correcting two defects in the vendor fine-tuning script that training loss does not reveal (Appendix A), and reach character error rate (CER) 0.225 on held-out cross-corpus text, against 0.397 for an exhaustively tuned from-scratch system and 0.437 for zero-shot cloning. We then compile the Wiktionary pronunciation record into a lexicon and a phoneme critic, and use that critic as the verifier in one round of rejection fine-tuning: CER 0.159 cross-corpus and 0.067 in-domain, with the voice still anonymous across all 202 training speakers. The same critic explains why the voice cannot yet be steered to a minority dialect: 229 of 12,311 training clips lean Ulster against 8,451 Munster. Pronunciation documentation, converted into a verifier, is a practical lever for low-resource speech synthesis, and a way to measure what the available data cannot support.
