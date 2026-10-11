---
title: "RISR: Residual-Informed Scientific Equation Discovery with Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11387"
tags: ["RISR", "符号回归", "残差引导"]
---

# RISR: Residual-Informed Scientific Equation Discovery with Large Language Models

提出残差引导的公式发现方法RISR，在LLM-SRBench上1%误差容限ID准确率达63.57%。

[阅读原文](https://arxiv.org/abs/2610.11387)

## 内容

arXiv:2610.11387v1 Announce Type: cross
Abstract: Symbolic regression combines structural search with numerical fitting, but aggregate fit scores do not describe how the remaining error varies across inputs. We introduce RISR, a residual-informed method that uses these error patterns to guide formula discovery and learn which corrections are worth fitting. A residual encoder compresses aligned inputs, targets, current predictions, and residuals into continuous tokens that condition a language model to propose formulas. For subsequent refinement, a dual-view relational encoder uses additive and regularized multiplicative residuals to predict the post-fit utility of candidate corrections. We evaluate RISR on scientific tasks from the LLM-SRBench. RISR achieves 63.57% and 38.50% ID accuracy at the 1% and 0.1% pointwise relative-error tolerances, respectively. The corresponding OOD accuracies are 56.07% and 38.24%. RISR outperforms the reported baselines using the same backbone. The results show that our residual-informed approach can improve numerical equation recovery.
