---
title: "Optimal Linear Regression Without a Variance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27983"
tags: ["线性回归", "无限方差", "高概率界"]
---

# Optimal Linear Regression Without a Variance

研究无限方差下高概率线性回归，提出残差剪枝黑盒归约并给出匹配下界。

[阅读原文](https://arxiv.org/abs/2611.27983)

## 内容

arXiv:2611.27983v1 Announce Type: cross
Abstract: We study high-probability linear regression in the infinite variance regime, wherecthe regression noise has only a finite conditional $\alpha$-moment $\nu$ for some unknown $\alpha\in(1,2)$, and the covariates may only have finite moments up to a given order (e.g., 4th moment). We give a black-box reduction that converts finite-variance regression procedures into weak-moment procedures. The reduction is based on empirical residual pruning and is agnostic to the moment exponent, the noise scale, the covariance, and the design moment. Under a finite fourth-moment condition on the covariates, any finite-variance subroutine attaining the sub-Gaussian rate yields the following when the number of samples $n$ is above a suitably defined threshold: Without knowing $\alpha$ or $\nu$, we have with probability at least $1-\delta$ that $ \|\widehat\theta-\theta^\*\|\_\Sigma
\lesssim\_\alpha
\nu^{1/\alpha}
\big(\frac{d+\log(1/\delta)}{n}\big)^{\frac{\alpha-1}{\alpha}}, $ where $d$ is the dimension, $\Sigma$ is the covariate covariance matrix, and $\|v\|\_\Sigma:=(v^\top\Sigma v)^{1/2}$. We further prove a matching minimax lower bound that holds under the same conditions. The reduction is computationally efficient whenever the finite-variance subroutine is. We also obtain a distribution-free prediction guarantee under a bounded raw $\alpha$-moment assumption on the response, and give an analogous $\alpha$-agnostic reduction for mean estimation.
