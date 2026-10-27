---
title: "VLMProbe: An Open-source Library for VLM Probing and Interpretation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33072"
tags: ["vlmprobe", "VLM可解释", "开源库"]
---

# VLMProbe: An Open-source Library for VLM Probing and Interpretation

开源库vlmprobe在统一模型接口下整合lens读出、注意力归因、因果干预与稀疏自编码器分析，并在匹配案例研究中比较各解释方法的一致性。

[阅读原文](https://arxiv.org/abs/2610.33072)

## 内容

arXiv:2610.33072v1 Announce Type: new
Abstract: Understanding how vision-language models use visual information requires connecting internal representations to model behavior. We present vlmprobe, an open-source library that integrates lens readouts, attention attribution, causal interventions, and sparse autoencoder (SAE) analysis within a common model interface. Shared adapters, calibration and checkpoint utilities, evaluation pipelines, and visualizations support systematic analysis across architectures. Using this framework, we compare methods across vision-language, language, and vision models through matched case studies and controlled evaluations of pretrained sparse dictionaries. The comparisons show that representation readouts and spatial explanations depend on the analysis objective and observation site, and that local attribution estimates can disagree with measured intervention effects. SAE evaluations further expose distinct trade-offs in reconstruction fidelity, concept readout, and spatial localization. Together, these results support combining multiple forms of evidence to evaluate an interpretation. vlmprobe provides a reusable basis for selecting methods, comparing their conclusions, and testing hypotheses about model behavior. The code is available on github.com/ubc-tea/vlm-probe
