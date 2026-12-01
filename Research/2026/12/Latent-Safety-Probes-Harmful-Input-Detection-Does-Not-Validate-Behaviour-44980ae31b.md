---
title: "Latent Safety Probes: Harmful-Input Detection Does Not Validate Behavioural Safety"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38465"
tags: ["安全探针", "十一门校验", "行为安全"]
---

# Latent Safety Probes: Harmful-Input Detection Does Not Validate Behavioural Safety

提出十一门验证契约审计潜空间安全探针，指出有害输入检测无法保证行为层面的安全。

[阅读原文](https://arxiv.org/abs/2611.38465)

## 内容

arXiv:2611.38465v1 Announce Type: new
Abstract: Latent safety probes read model activations at low cost. Their use in behavioural evaluation requires evidence that they predict model responses, beyond recognising harmful requests. We introduce an eleven-gate validation contract and apply it across four open instruction-tuned families and five safety scenarios. The audit identifies comparator choice and evaluation protocol as determinants of a probe's apparent advantage. A separate post-submission study uses content-group splits, training-only model selection and new supervised readers. A fixed-layer, prompt-only reader reaches 0.983 AUROC against judge-derived behavioural labels on Llama. It also distinguishes safe from unsafe responses within harmful requests. Frozen input readers exceed a frozen lexical baseline on an external source, providing distinct evidence for input transfer. White-box perturbations reverse rankings across the tested archived S01 configurations and transfer across co-located heads. Intervention methods disagree under the specified causal criterion across the model families. The contract makes these predictive, robustness and causal findings separately testable. All reported judges are open-weight, with no hosted-API calls. Code and data are available at https://github.com/FujitsuResearch/latent-safety-bench.
