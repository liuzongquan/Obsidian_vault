---
title: "VeilLens: Explainable and Granular Analysis and Protection Against Visual Privacy Risks Beyond Visible Appearance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40506"
tags: ["VeilLens", "视觉隐私", "VLM风险"]
---

# VeilLens: Explainable and Granular Analysis and Protection Against Visual Privacy Risks Beyond Visible Appearance

提出可解释视觉隐私保护框架，组合隐私推理风险平均降低48.7%，街区级定位成功率降至14.6%。

[阅读原文](https://arxiv.org/abs/2611.40506)

## 内容

arXiv:2611.40506v1 Announce Type: cross
Abstract: Recent vision-language models (VLMs) have substantially elevated the threat level of visual privacy. A single shared image can reveal sensitive information not only through explicit identifiers, but also through weak and compositional cues that enable semantic reasoning about identity, precise locations, and social relationships. Existing visual privacy tools primarily target predefined visible identifiers or apply generic image transformations, making them ill-suited for reasoning-capable VLM attackers and offering limited explainability, granularity, and user control. We present VeilLens, an explainable framework that identifies and grounds privacy-relevant cues, protects them through controllable generative editing, and verifies residual leakage in an iterative reasoning--grounding--editing--verification loop. We evaluate VeilLens on 1,454 images with more than 20,000 VLM API calls across compositional privacy, geolocation, and social-relationship inference. VeilLens reduces mean inferred privacy risk by 48.7% on 500 compositional-privacy images and block-level ($\leq 0.5$ km) geolocation success from 40.2% to 14.6% under Gemini-3.1-Pro-Preview. A 25-participant user study shows improved privacy awareness while preserving image utility, with 70.7% of responses preferring the protected images.
