---
title: "Causal Front-Door Adjustment for Robust Jailbreak Attacks on LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.05444"
tags: ["CFA^2", "越狱攻击", "前门调整"]
---

# Causal Front-Door Adjustment for Robust Jailbreak Attacks on LLMs

提出因果前门调整攻击CFA^2，在HarmBench上对四个开源LLM表现强劲。

[阅读原文](https://arxiv.org/abs/2602.05444)

## 内容

arXiv:2602.05444v3 Announce Type: replace
Abstract: Jailbreak attacks on safety-aligned LLMs are increasingly effective, yet attack success alone does not reveal whether compliance is driven by preserved task intent, suppressed safety signals, or attack-specific artifacts. We use Pearl's front-door adjustment to motivate separating task-relevant semantics from safety-related variation. We propose Causal Front-Door Adjustment Attack (CFA^2), a white-box framework that operationalizes this perspective in LLM latent space using Sparse Autoencoders, contrastive datasets, and weight orthogonalization. After offline calibration, CFA^2 enables efficient generation without per-prompt iterative optimization, performs strongly on HarmBench across four open-source LLMs, and provides source-side signals for same-family black-box prompt transfer.
