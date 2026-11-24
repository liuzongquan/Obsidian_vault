---
title: "Vision-Language Truck Driving Advisories Grounded in Provincial Rules and Forecast Risks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28079"
tags: ["VLM", "卡车驾驶建议", "风险预测"]
---

# Vision-Language Truck Driving Advisories Grounded in Provincial Rules and Forecast Risks

结合规则检索与风险预测蒸馏3B驾驶建议模型，四省数据94.6%通过一致性检查。

[阅读原文](https://arxiv.org/abs/2611.28079)

## 内容

arXiv:2611.28079v1 Announce Type: new
Abstract: Vision-language models (VLMs) can generate context-aware driving advisories, but their outputs may conflict with road conditions or traffic rules, and they typically address a hazard only once it is visible. This matters for long-haul trucking, where heavy trucks need long stopping distances and a single trip may cross several jurisdictions with different traffic regulations. This paper proposes a data generation and distillation framework that integrates structured scene understanding, risk forecasting, and traffic-rule retrieval to generate truck driving decisions and natural-language advisories, with a consistency check on every record. The records, written by an 8B teacher, are then used to distill a 3B-parameter student model for onboard deployment. We also introduce a dashcam dataset covering four Canadian provinces, comprising 11,142 annotated lane-marking frames and 9,494 driving segments. On held-out driving data across all four provinces, the student passes the consistency check in 94.6% of the segments, against 20.2% for the untuned 8B teacher, and announces 26.2% of the risks in the next 10 to 30 seconds before they appear. Of the generated advisories, 97.7% conform to the provincial traffic rules and guidance. These findings suggest that the framework can produce rule-conforming training data for compact driving advisory models.
