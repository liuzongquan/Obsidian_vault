---
title: "Metric-Dependent Annotation Saturation for Learning from Label Distributions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29797"
tags: ["标签分布", "标注饱和", "NLI"]
---

# Metric-Dependent Annotation Saturation for Learning from Label Distributions

在ChaosNLI上微调NLI模型，发现所需标注者数量随评测指标饱和，熵相关需约20-50人而分布匹配约10人即饱和。

[阅读原文](https://arxiv.org/abs/2605.29797)

## 内容

arXiv:2605.29797v2 Announce Type: replace
Abstract: When annotators disagree on a label, the disagreement itself carries signal - and the number of annotators needed to capture it depends on the evaluation metric. We fine-tune NLI models on label distributions subsampled from ChaosNLI, a dataset providing 100 independent annotator judgments per item, and identify metric-dependent saturation. In our 3-class NLI setting, entropy correlation - whether the model identifies which items elicit disagreement - requires N ~ 20-50 annotators to converge, while distributional match (KL divergence) saturates by N ~ 10 (87-95% of improvement across five model seeds); the specific thresholds are estimates for this setting, and it is the phenomenon, not the constants, that we expect to generalize. This finding rests on a prior observation: soft labels carry item-specific signal that label smoothing cannot replicate. Across five smoothing intensities, entropy correlation clusters at r ~ 0.45-0.49, while soft labels reach r = 0.643 (p < 0.001); per-item analysis traces this gap to smoothing's inability to distinguish ambiguous items from clear ones. The soft label advantage replicates across two architectures (DeBERTa, RoBERTa) and a non-NLI-pretrained baseline; differential saturation additionally appears in an exploratory cross-domain evaluation on content safety. These results suggest that annotation budgets should be informed by the target evaluation metric rather than set uniformly.
