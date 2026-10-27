---
title: "REACT: Representational Early Analysis and Control of Chain-of-Thought Trajectories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32113"
tags: ["REACT", "CoT干预", "激活引导"]
---

# REACT: Representational Early Analysis and Control of Chain-of-Thought Trajectories

对早期CoT隐状态施加单次安全方向干预，DeepSeek-R1-Distill-8B全安全输出率从29.06%升至82.05%。

[阅读原文](https://arxiv.org/abs/2610.32113)

## 内容

arXiv:2610.32113v1 Announce Type: cross
Abstract: Chain-of-thought (CoT) generation offers an opportunity to intervene before a reasoning model completes its answer. But does the point at which risk is easiest to detect also offer the most effective control? We study this question with REACT, a conditional activation intervention that learns a safety direction from paired safe and unsafe trajectories and applies it once to an early CoT hidden state. The model weights remain frozen, and all subsequent tokens are generated without further edits. To study timing, we train directions separately at each of the first five CoT positions and evaluate ungated edits with full post-edit regeneration. Across three distilled reasoning models and three generation seeds, the strongest gains concentrate in a two- to three-token early window; on DeepSeek-R1-Distill-Llama-8B, the effect falls to approximately zero at the fourth and fifth tokens, even though later states can be more predictive of risk. This separates risk readability from effective control: intervention timing must be evaluated through its effect on subsequent generation. On the same 8B model, REACT raises the rate of fully safe CoT-answer outputs on StrongREJECT-273 from 29.06% to 82.05%, while keeping benign refusal and usefulness near baseline. An anonymized implementation is available at https://anonymous.4open.science/r/REACT\_official2-333B.
