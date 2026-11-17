---
title: "Model Immunization Beyond Condition Numbers: The Importance of Plateau Regions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20472"
tags: ["模型免疫", "有害微调", "BECON"]
---

# Model Immunization Beyond Condition Numbers: The Importance of Plateau Regions

将模型免疫理论扩展到平台区域，提出高效Hessian估计的免疫算法，在微调即服务等三种场景抵御有害微调。

[阅读原文](https://arxiv.org/abs/2611.20472)

## 内容

arXiv:2611.20472v1 Announce Type: cross
Abstract: Harmful fine-tuning can rapidly compromise safety alignment in Large Language Models, underscoring the vulnerability of deployed models to post-release modification. While prior work motivates model immunization by inducing ill-conditioned curvature to slow harmful optimization, this approach is not scalable due to the high computational cost of Hessian estimation. We refine this paradigm by extending the theoretical framework to prioritize plateau regions alongside curvature. We further introduce an immunization algorithm based on efficient Hessian estimation and bounds on the extremal singular values of the Hessian. We demonstrate the proposed immunization framework in three applications: (i) Fine-tuning-as-a-service settings where benign user data may be mixed with poisoned harmful data, (ii) open-weight settings where an adversary can fine-tune on harmful-only data with varied training dynamics, and (iii) robust unlearning, where immunized models better resist relearning attacks after unlearning. Extensive experiments confirm that our approach achieves robust defense against adversarial fine-tuning while largely maintaining general utility and downstream trainability. Our code is available at https://github.com/minhquoc0712/BECON.
