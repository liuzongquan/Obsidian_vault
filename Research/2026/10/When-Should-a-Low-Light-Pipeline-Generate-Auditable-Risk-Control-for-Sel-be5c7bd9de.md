---
title: "When Should a Low-Light Pipeline Generate? Auditable Risk Control for Selective Generative Enhancement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21335"
tags: ["VetoNet", "低光增强", "风险控制"]
---

# When Should a Low-Light Pipeline Generate? Auditable Risk Control for Selective Generative Enhancement

论文提出VetoNet，对低光生成增强进行区域级认证否决，按风险预算选择性覆盖修复专家。

[阅读原文](https://arxiv.org/abs/2610.21335)

## 内容

arXiv:2610.21335v1 Announce Type: new
Abstract: Generative low-light enhancers recover plausible texture but may hallucinate structure; restoration networks preserve structure but can leave regions under-enhanced, and neither advantage is spatially uniform. Therefore, we formulate selective generative enhancement as a decision problem: determine where overriding a frozen base expert is beneficial and refuse to switch when the evidence is insufficient. We propose VetoNet, an auditable regional routing framework centered on a certified veto. It first measures the complementary strengths and routing direction of a frozen restoration generative pair, then predicts the utility of regional overrides from deployment-available signals alone and admits an override only when a distribution-free harm-budget certificate says the perceptual (LPIPS) risk budget allows it. Experiments across multiple expert pairs and domains show that VetoNet adapts its routing behavior to the strength and reliability of the available evidence. When expert complementarity is sufficiently predictable, it achieves statistically significant certified gains; when the relative strengths of the experts change, it correspondingly reverses the routing direction; and when routing evidence is weak or affected by cross-domain shift, it conservatively vetoes switching.
