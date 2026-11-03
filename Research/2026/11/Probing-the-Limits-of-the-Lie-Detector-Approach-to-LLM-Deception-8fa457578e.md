---
title: "Probing the Limits of the Lie Detector Approach to LLM Deception"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.10003"
tags: ["谎言探针", "欺骗检测", "非虚假陈述"]
---

# Probing the Limits of the Lie Detector Approach to LLM Deception

实验表明谎言探针难以检测真实但具欺骗性的陈述，暴露其关键盲点。

[阅读原文](https://arxiv.org/abs/2603.10003)

## 内容

arXiv:2603.10003v2 Announce Type: replace
Abstract: A strand of mechanistic approaches to deception in large language models (LLMs) relies on "lie detectors" - truth probes aimed to identify model outputs that are internally represented as false. This lie detector approach to LLM deception implicitly assumes that deception is coextensive with lying. This paper challenges that assumption by experimentally investigating whether LLMs can produce deceptive statements that are not false and whether truth probes (if naively applied as deception detectors) fail to detect such behavior. In doing so, we make four core contributions: First, we provide a dataset of manually written examples of deceptive non-falsities grounded in linguistic theory. Second, we show across six open-source LLMs of different sizes and families that some models can select these deceptive non-falsities in a forced-choice task. Third, we demonstrate that while truth probes trained on a standard true-false dataset perform well at detecting false outputs, they perform significantly worse at detecting deceptive non-falsities. We view this as substantiating the worry that naive applications of truth probes as deception detectors suffer from a critical blind spot. Fourth, we explore whether training deception probes in dialogical contexts or including misleading non-false statements in the training improves the deception detection rate.
