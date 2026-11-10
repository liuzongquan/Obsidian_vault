---
title: "Physics-Unrolled Neural Operator for Accelerating High-Fidelity Wireless Ray Tracing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.18495"
tags: ["RayNO", "射线追踪", "神经算子"]
---

# Physics-Unrolled Neural Operator for Accelerating High-Fidelity Wireless Ray Tracing

提出物理展开神经算子，从低保真射线追踪重建高保真无线电地图，耗时从28秒降至0.11秒。

[阅读原文](https://arxiv.org/abs/2608.18495)

## 内容

arXiv:2608.18495v2 Announce Type: replace-cross
Abstract: Site-specific wireless design relies on ray tracing to predict how signal strength varies across a floorplan, but a converged indoor radio map takes tens of seconds to simulate and planning a single building requires thousands of them. A learned surrogate can remove most of that cost, yet training one runs into a second problem: high-fidelity labels are exactly what is too expensive to produce at scale, so the affordable labels come from finite-ray simulations that carry residual Monte Carlo noise. We address this with RayNO, a physics-unrolled neural operator that reconstructs the converged output of a ray tracer from one cheap low-fidelity run and scene priors. Rather than treating a radio map as a generic image, RayNO refines the field through three stages matched to reflection, diffraction, and scattering, each supervised by a label of matching physical complexity. We prove that when the label error is conditionally unbiased the learned operator can end up closer to the high-fidelity reference than the labels it was trained on, and we verify that condition directly in the simulator using repeated independent ray seeds. Across diverse floorplans, RayNO outperforms image-to-image baselines, wireless learning models, monolithic neural operators, and classical multi-fidelity regression on both image-quality and wireless deployment metrics, while reducing the cost of a high-fidelity map from roughly 28 s to 0.11 s.
