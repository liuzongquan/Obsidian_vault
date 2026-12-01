---
title: "Signed Symmetric Quantization for Few-Bit Integers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.08779"
tags: ["有符号对称量化", "低比特", "量化误差"]
---

# Signed Symmetric Quantization for Few-Bit Integers

提出有符号对称量化与闭式符号规则，把额外可表示值放在主导离群尾部，在Qwen3等模型上无额外推理开销地降低困惑度。

[阅读原文](https://arxiv.org/abs/2607.08779)

## 内容

arXiv:2607.08779v2 Announce Type: replace-cross
Abstract: The signed integer alphabet contains one more negative representable value than positive. Yet, by convention, the standard symmetric quantizer takes its scale to be strictly positive, fixing the extra representable value on the negative tail and possibly clipping positive outliers. In this work, we show that such clipping is a non-trivial source of quantization error at few-bit precision. Asymmetric quantization can address this problem with a zero point, shifting the grid toward the observed data range; however, this flexibility is well-known to carry inference overhead. We therefore highlight signed symmetric quantization as a third option that retains the runtime profile of symmetric quantization without the overhead of the asymmetric format. In particular, the sign of the scale chooses which tail receives the extra representable value, toggling the polarity of the grid rather than shifting it with a zero point. The strictly positive convention is near-universal, but the choice of grid polarity has not yet been systematically analyzed; our theoretical analysis therefore offers three main results. First, we establish that placing the extra representable value on the dominant-outlier tail is conditionally bound-optimal on $\ell\_2$ weight reconstruction error; the condition holds for 88-99% of weight groups across the pre-trained large language models (LLMs) we evaluated at low bit widths. Second, we derive a new closed-form sign rule that directly minimizes the exact $\ell\_2$ weight reconstruction error at any fixed scale magnitude. Third, we show that negating the scale of a standard symmetric quantizer is analytically equivalent to a unit zero-point shift on the same alphabet. We empirically evaluate models from the Qwen3, Qwen3.5, and Llama3 families, and observe improvement in perplexity and downstream accuracy over the strictly positive absmax grid at no extra inference cost.
