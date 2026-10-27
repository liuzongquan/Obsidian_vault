---
title: "The Emergence and Sparsification of a Syntactic Circuit"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33299"
tags: ["句法电路", "Pythia", "机制可解释"]
---

# The Emergence and Sparsification of a Syntactic Circuit

论文追踪pythia-1b与十个pythia-410m种子的主谓一致电路，发现该能力早期弥散习得、随后持续重组并显著稀疏化，控制注意力头发生替换。

[阅读原文](https://arxiv.org/abs/2610.33299)

## 内容

arXiv:2610.33299v1 Announce Type: new
Abstract: To understand the emergence of grammatical behavior in language models, we track circuits for subject-verb number agreement in pythia-1b and ten seeds of pythia-410m across training. We find that subject-verb agreement is learned early, and is initially handled by a diffuse collection of neurons. However, after agreement behavior has stabilized, the mechanisms responsible for it continue to reorganize. The attention heads which mediate agreement often shift during training: in the case of pythia-1b, behavior is controlled by two heads early in training but by a third (different) head later. Furthermore, the circuit shrinks over training, with pythia-1b's final circuit being strikingly sparse. We take these results to be informative about how linguistic knowledge emerges and is represented in a language model.
