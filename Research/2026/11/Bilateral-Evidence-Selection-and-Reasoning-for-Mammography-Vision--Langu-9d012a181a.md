---
title: "Bilateral Evidence Selection and Reasoning for Mammography Vision--Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25418"
tags: ["BESR", "乳腺钼靶", "视觉token"]
---

# Bilateral Evidence Selection and Reasoning for Mammography Vision--Language Models

提出BESR双侧证据选择与推理方法，在视觉token预算下保留病灶及对侧上下文，提升乳腺钼靶诊断。

[阅读原文](https://arxiv.org/abs/2611.25418)

## 内容

arXiv:2611.25418v1 Announce Type: cross
Abstract: Medical vision--language models (VLMs) often need to identify small, subtle lesions within high-resolution images containing extensive normal anatomy and redundant visual information. Visual-token compression improves efficiency, but preserving salient regions alone can discard the context needed for diagnostic interpretation. This context can extend across images: in bilateral mammography, the opposite breast provides a patient-specific anatomical reference. Yet retaining such evidence does not ensure that the model uses it effectively. We propose Bilateral Evidence Selection and Reasoning (BESR), which connects evidence preservation with comparative assessment through a bilateral-guided token selector and a bilateral reward. Under a shared token budget, the selector jointly prioritizes lesion appearance and its local and bilateral context, while the reward encourages assessments that benefit from the preserved comparison. Experiments on a bilateral dataset constructed from CBIS-DDSM and on VinDr-Mammo demonstrate improved evidence retention and diagnostic performance under constrained visual-token budgets. Inference benchmarking further shows reduced prefill latency.
