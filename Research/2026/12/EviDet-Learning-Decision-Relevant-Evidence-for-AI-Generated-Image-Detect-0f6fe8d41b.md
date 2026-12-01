---
title: "EviDet: Learning Decision-Relevant Evidence for AI-Generated Image Detection and Faithful Explanation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41218"
tags: ["EviDet", "证据图", "生成图像检测"]
---

# EviDet: Learning Decision-Relevant Evidence for AI-Generated Image Detection and Faithful Explanation

提出EviDet，学习决策相关证据图并约束解释，提升AI生成图像检测与解释忠实度。

[阅读原文](https://arxiv.org/abs/2611.41218)

## 内容

arXiv:2611.41218v1 Announce Type: new
Abstract: As generative models make AI-generated images harder to distinguish from real ones, reliable image forensics is essential to identify misinformation. Recent methods combine detection with natural-language explanations, yet rarely test whether these explanations reflect the evidence behind the decision. Such explanations may read as plausible but not faithful, describing artifacts absent from the image. To address this gap, we introduce EviDet, a framework that learns a decision-relevant evidence map ($E$) to anchor both detection and explanation. In the detection stage, low-level artifacts are extracted as candidate cues by the Multi-Scale Resampling Prior (MSRP) module and fused with self-supervised features to form $E$, guiding fine-grained classification over real, fully synthetic, and tampered images. The Evidence Masking Verification (EMV) module then intervenes on features during training, driving $E$ to reflect the decision's evidence. In the explanation stage, an Evidence-Guided Explainer (EGE) reduces unsupported forensic claims by grounding an LLM in $E$ via evidence-null contrastive decoding. Extensive experiments demonstrate state-of-the-art performance: 99.4% accuracy on SID-Set, 97.7% accuracy on unseen diffusion generators of OpenSDID, and a reduction of the hallucination rate (CHAIR) from 0.73 to 0.54 over standard decoding. These results support the evidence map $E$ as a measurable link between accurate detection and faithful explanation.
