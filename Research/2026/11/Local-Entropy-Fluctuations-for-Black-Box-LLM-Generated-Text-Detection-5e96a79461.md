---
title: "Local Entropy Fluctuations for Black-Box LLM-Generated Text Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.33767"
tags: ["RelPPR", "文本检测", "黑盒检测"]
---

# Local Entropy Fluctuations for Black-Box LLM-Generated Text Detection

提出RelPPR指标，利用局部熵波动检测黑盒LLM生成文本，在指令文本上表现更稳。

[阅读原文](https://arxiv.org/abs/2610.33767)

## 内容

arXiv:2610.33767v3 Announce Type: replace
Abstract: Zero-shot detection of machine-generated text is vital for mitigating the risks of large language models (LLMs) misuse. While the state-of-the-art dual-model detectors and resampling-based detectors outperform single-model statistical detectors on unprompted continuations, they suffer a catastrophic breakdown on instruction-conditioned text in the black-box setting, where the source model is unknown. We analyze this failure and trace it to poor prompt conditioning for resampling-based methods and diminished cross-model discrepancy for dual-model detectors. Motivated by recent studies that human writing maintains a steady, uniform information flow, whereas machine-generated text exhibits sharp, localized entropy fluctuations, we propose a new metric, the Relative Peak Prominence Rate (RelPPR) to capture this structural contrast along the entropy trajectory and further leverage it as a signal for LLM-generated text detection. Extensive evaluations across diverse model families and datasets demonstrate that RelPPR achieves state-of-the-art black-box detection performance and remains the most reliable detector under various practical situations. Our code is available at https://github.com/brushing-git/entropy-llm-detector.
