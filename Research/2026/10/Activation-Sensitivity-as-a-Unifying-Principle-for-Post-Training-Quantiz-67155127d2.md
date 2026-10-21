---
title: "Activation Sensitivity as a Unifying Principle for Post-Training Quantization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.11663"
tags: ["PTQ", "激活敏感度", "SAQ-GPTQ"]
---

# Activation Sensitivity as a Unifying Principle for Post-Training Quantization

统一AWQ与GPTQ等后训练量化方法为梯度加权激活敏感度，提出SAQ-GPTQ降低INT3与INT4误差。

[阅读原文](https://arxiv.org/abs/2601.11663)

## 内容

arXiv:2601.11663v2 Announce Type: replace-cross
Abstract: Post-training quantization (PTQ) methods for large language models compress pretrained weights to low bit-widths without retraining by optimizing layer-local proxy objectives. Activation-aware scaling methods such as AWQ protect input channels with large activation norms, whereas second-order error-compensation methods such as GPTQ redistribute rounding error using the inverse of the unweighted input covariance matrix. We show that both paradigms -- along with diagonal Fisher quantization, block reconstruction, and Hadamard rotation methods -- are special cases of minimizing a single loss-derived quadratic form governed by gradient-weighted activation sensitivity. From a Gauss-Newton expansion of the task loss at a linear layer $Y = X W^\top$, we prove that under isotropic output curvature the expected excess loss from weight perturbation $\Delta W$ reduces to $\frac{1}{2 d\_{\mathrm{out}}}\operatorname{Tr}(\Delta W H\_D \Delta W^\top)$, where $H\_D = \frac{1}{n} X^\top D X$ weights each calibration token's outer product by its squared output-gradient norm $D\_{tt} = \|\nabla\_{y\_t}\mathcal{L}\|\_2^2$. Within this framework, AWQ corresponds to a diagonal approximation of $H\_D$ with uniform token weights ($D = I\_n$) optimized via channel scaling, while GPTQ corresponds to Cholesky error compensation on $H\_D$ under $D = I\_n$. We derive closed-form optimal scaling exponents for diagonal sensitivity protection, formulate sensitivity-weighted Cholesky quantization (SAQ-GPTQ) on $H\_D$, and prove bounds on token-gradient heterogeneity bias, cross-layer error amplification across residual blocks, and finite-sample calibration concentration. Controlled numerical simulations confirm that under token-gradient heterogeneity, replacing $X^\top X$ with $X^\top D X$ preserves $>99\%$ top-channel saliency recall and reduces INT3/INT4 excess loss by roughly $3\times$ over unweighted GPTQ.
