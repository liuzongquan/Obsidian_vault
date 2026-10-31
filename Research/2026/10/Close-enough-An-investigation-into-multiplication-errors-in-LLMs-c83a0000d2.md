---
title: "\"Close enough?\" An investigation into multiplication errors in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38634"
tags: ["乘法错误", "数值推理", "Qwen"]
---

# "Close enough?" An investigation into multiplication errors in LLMs

论文在16991道乘法题上分析小模型错误，发现其不符合加法式噪声量化，低位错误偏向保持奇偶性。

[阅读原文](https://arxiv.org/abs/2610.38634)

## 内容

arXiv:2610.38634v1 Announce Type: new
Abstract: Large language models (LLMs) frequently fail at multi-digit arithmetic, but the underlying mechanisms governing these failures remain poorly understood. While recent work demonstrates that addition errors follow a "noisy quantisation" model localised around carry boundaries, whether this framework generalises to multiplication remains an open question. In this work, we evaluate multiplication capabilities across several small base LLMs on a dataset of 16,991 problems spanning varied operand lengths. We show that multiplication errors do not conform to the addition-style noisy quantisation model. Instead, we uncover a novel error regime in small Qwen models: errors in lower-order columns predominantly preserve parity. Conversely, higher-order digit errors shift toward off-by-one carry failures. Our findings suggest that arithmetic computation in LLMs relies on distinct, multi-periodic internal representations where parity is tracked more robustly than exact digit identity, providing new mechanistic insights into numerical reasoning in transformers.
