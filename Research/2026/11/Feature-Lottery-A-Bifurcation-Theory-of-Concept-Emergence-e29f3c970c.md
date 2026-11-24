---
title: "Feature Lottery? A Bifurcation Theory of Concept Emergence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.24057"
tags: ["特征彩票", "分岔理论", "SAE训练"]
---

# Feature Lottery? A Bifurcation Theory of Concept Emergence

用GMM探针与分岔理论刻画表征结构涌现，提出无标签相坐标β/βc并解释grokking延迟泛化。

[阅读原文](https://arxiv.org/abs/2605.24057)

## 内容

arXiv:2605.24057v2 Announce Type: replace-cross
Abstract: Neural networks learn structured representations at specific points during training, yet pinpointing these transitions usually requires post-hoc, label-dependent metrics. We introduce a bifurcation theory of representation dynamics to detect these moments in real time. By analyzing a passive GMM probe on an evolving encoder, we show that the emergence of structure corresponds to a supercritical pitchfork bifurcation driven by the loss Hessian. Comparing a theoretically predictable zero-crossing ($\beta\_c$) with the network's current state ($\beta$) yields a dynamic ratio, $\beta(t)/\beta\_c(t)$. Computed solely from hidden states, this ratio is a universal, label-free phase coordinate for representation dynamics. We validate the four transition regimes this coordinate predicts across diverse settings: sparse autoencoders (SAEs) on language models (Pythia), self-supervised learning (CIFAR), and grokking (modular arithmetic). Crucially, under finite dissipation, macroscopic symmetry breaking can lag the initial zero-crossing by orders of magnitude, providing a rigorous dynamical explanation for delayed generalization in grokking. Microscopically, the theory predicts that the bifurcation creates a shared unstable subspace that forces collective symmetry breaking. We call this the \emph{feature lottery} in SAE training: a feature's eventual interpretability is determined very early on. Just $5\%$ into training, early atom purity strongly predicts final purity at convergence: atoms in the top $10\%$ at the $5\%$ mark reach a final POS purity of $0.82$, versus $0.47$ for the bottom $10\%$ and $0.22$ for chance. Beyond explaining how concepts emerge, $\beta/\beta\_c$ is a practical early-warning indicator of training health, capturing the onset of usable structure, the crystallization of feature identities, and the beginning of representation collapse many epochs before downstream metrics react.
