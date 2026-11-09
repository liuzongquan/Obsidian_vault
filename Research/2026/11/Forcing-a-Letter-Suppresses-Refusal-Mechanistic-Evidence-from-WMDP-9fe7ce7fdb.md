---
title: "Forcing a Letter Suppresses Refusal: Mechanistic Evidence from WMDP"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08639"
tags: ["选择题格式", "拒答抑制", "WMDP"]
---

# Forcing a Letter Suppresses Refusal: Mechanistic Evidence from WMDP

用tuned lens与消融揭示多选题格式使模型快速承诺答案字母，激活远离拒答方向并抑制安全拒答。

[阅读原文](https://arxiv.org/abs/2611.08639)

## 内容

arXiv:2611.08639v1 Announce Type: new
Abstract: Safety benchmarks for large language models (LLMs) commonly use multiple-choice question (MCQ) format. However, prior studies documented that MCQ format reduces refusal rates, which may significantly affect the safety behavior of the model. We provide a first mechanistic explanation of this effect on the Weapons of Mass Destruction Proxy (WMDP) dataset across two models - Llama-3.1-8B and Qwen3-8B. First, we use the tuned lens technique to show that when processing MCQ the model commits to an answer-letter token very quickly, which is in contrast to the gradual refusal build-up in open-ended formats. Additionally, we observe that activations on the MCQ format lie roughly 3x further from the refusal direction, compared with their open-ended counterparts. Moreover, ablating the attention heads that carry the MCQ format answer increases the refusal, which is a direct evidence that the MCQ answer-selection competes with refusal. These findings indicate that MCQ safety scores primarily measure knowledge capabilities and do not assess the safety-mechanisms.
