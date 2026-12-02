---
title: "Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00985"
tags: ["Manina-4B", "GUI定位", "单次前向"]
---

# Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget

发布Manina-4B-HD，单次前向1280视觉令牌，ScreenSpot-v2移动端达96.81%。

[阅读原文](https://arxiv.org/abs/2612.00985)

## 内容

arXiv:2612.00985v1 Announce Type: cross
Abstract: Graphical user interface (GUI) agents operating on real mobile devices require accurate visual grounding under tight compute and resolution budgets. Standard vision-language models (VLMs) formulate click localization as autoregressive coordinate token generation, incurring multi-step decoding latency and exhibiting systematic errors on unlabeled mobile icons and wide interactive rows. We present Manina-4B-HD-1.0, a 4-billion-parameter single-pass GUI grounding model built on Qwen/Qwen3.5-4B. Operating within a strict cap of 1,280 visual tokens per screen in a single forward pass - without multi-turn zoom-in cropping or test-time ensembles - Manina-4B-HD-1.0 achieves 96.81% (485/501) on ScreenSpot-v2 mobile and 94.18% (1,198/1,272) (support\_kl) / 94.34% (1,200/1,272) (support\_kl\_iou) across the full ScreenSpot-v2 benchmark, cutting mobile icon localization errors by 36.4% relative to the Qwen/Qwen3.5-4B base model at the identical visual token budget and outperforming 8B-scale baselines such as UI-Venus-1.5-8B (96.6%). In downstream end-to-end evaluation across all 133 native iOS tasks of iOSWorld under strict Vision-Only observation (zero XML accessibility trees), pairing Manina-4B-HD-1.0 with gpt-4o-2024-11-20 reaches 26.3% full-task pass rate (65.5% rubric criterion satisfaction), matching Claude Opus 4.6 (26.3%) and surpassing GPT-5.4 (20.3%). Open research weights and reproducible evaluation code are available at https://huggingface.co/manina-ai/Manina-4B-HD-1.0 .
