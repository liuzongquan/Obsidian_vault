---
title: "Open-Jev Judgments on CallScreenBench: Calibrated One-Pass Scam Screening with a Small Language Model"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.23959"
tags: ["JevLite", "诈骗电话筛查", "读数校准"]
---

# Open-Jev Judgments on CallScreenBench: Calibrated One-Pass Scam Screening with a Small Language Model

用Qwen3-4B的LoRA微调做一次前向校准读数筛查诈骗电话，AUROC 0.974、单次决策64.5ms。

[阅读原文](https://arxiv.org/abs/2609.23959)

## 内容

arXiv:2609.23959v2 Announce Type: replace
Abstract: Screening a phone call for fraud needs a trustworthy probability after every caller turn, in milliseconds. Jev-style typed decisions promise exactly that: declared options go in, one calibrated probability per option comes out of a single forward pass, with no generated text. We test an open implementation of this readout, JevLite, on scam-call screening: Qwen3-4B is LoRA-tuned so that the temperature-scaled softmax over two answer-label logits is P(scam). On 41 held-out CallScreenBench scenarios (577 per-turn decisions) a three-seed ensemble reaches AUROC .974 with calibration error .052, non-inferior to an LLM judge (MiniMax-M3) at a pre-registered .02 margin, with no false alarms on legitimate calls, decisions 1.14 turns earlier under the same hang-up rule, and 64.5 ms per decision on one consumer GPU, 4.9x lower than the same backbone fine-tuned to generate its answer. The gain is in the readout and calibration, not accuracy: a fine-tuned ModernBERT encoder is not significantly worse, the recipe was selected with test-set exposure, and all callers are synthetic. We claim no architectural novelty; the contribution is the application and an evaluation reporting calibration, false alarms and decision timing alongside AUROC.
