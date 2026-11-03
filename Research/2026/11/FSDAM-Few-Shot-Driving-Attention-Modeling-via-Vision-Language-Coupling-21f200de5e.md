---
title: "FSDAM: Few-Shot Driving Attention Modeling via Vision-Language Coupling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.12708"
tags: ["FSDAM", "驾驶注意力", "少样本"]
---

# FSDAM: Few-Shot Driving Attention Modeling via Vision-Language Coupling

提出FSDAM，用90个标注样本联合预测驾驶注意力并生成结构化解释。

[阅读原文](https://arxiv.org/abs/2511.12708)

## 内容

arXiv:2511.12708v3 Announce Type: replace
Abstract: Understanding not only where drivers look but also why their attention shifts is essential for interpretable human-AI collaboration in autonomous driving. Driver attention is not purely perceptual but semantically structured. Thus attention shifts can be learned through minimal semantic supervision rather than dense large-scale annotation. We present FSDAM (Few-Shot Driver Attention Modeling), a framework that achieves joint spatial attention prediction and structured explanation generation using 90 annotated examples. Our key insight is to decompose attention into an explicit reasoning representation, including scene context, current focus, anticipated next focus, and causal explanation, and to learn next-focus anticipation through minimal-pair supervision. To address task conflict and large sample requirements of existing models, and to mitigate task interference under limited data, we introduce a novel dual-pathway architecture in which separate modules handle spatial prediction and caption generation. In addition, we use a training-only vision-language alignment mechanism that injects semantic priors into spatial learning without increasing inference complexity, mitigating task interference under few-shot training. Despite extreme data scarcity, FSDAM achieves competitive performance in gaze prediction, and generates coherent, context-aware structural reasoning for improved interpretability. The model further demonstrates strong zero-shot generalization across multiple driving benchmarks. These results suggest that semantically grounded attention modeling enables data-efficient learning and provides a scalable path toward explainable driver attention systems in data-constrained environments.
