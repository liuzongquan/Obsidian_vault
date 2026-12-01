---
title: "Sizing Up Vision-Language Models: Metric Size Estimation and Comparison on Real-World Product Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39015"
tags: ["VLM尺寸估计", "ABO数据集", "场景上下文"]
---

# Sizing Up Vision-Language Models: Metric Size Estimation and Comparison on Real-World Product Images

在4,725件ABO商品上评测四个VLM的三轴尺寸估计，发现场景上下文比提示工程更能降低误差。

[阅读原文](https://arxiv.org/abs/2611.39015)

## 内容

arXiv:2611.39015v1 Announce Type: new
Abstract: Estimating real-world object dimensions from a single image is a long-standing computer vision challenge with practical relevance to e-commerce, interior design, and product visualization. Vision-language models (VLMs) are increasingly used for such perception tasks, yet whether they can recover metric size accurately, rather than merely plausibly, remains open. We investigate this using a curated, manually verified 4,725-item subset of the Amazon Berkeley Objects (ABO) dataset, benchmarking four VLMs on direct three-axis size estimation with native reasoning disabled where the provider's API permits it. All four models clearly outperform a category-median baseline that knows only the product type (8-19 cm vs. 26 cm mean absolute error on the longest side), so their estimates are not merely category priors. Comparing a product-cutout-only condition against one adding scene context, we find scene context consistently improves accuracy, reducing MAE and MARE in every case, with the largest gains for product types whose scale is ambiguous from the cutout alone. A separate sweep of elaborate prompting strategies yielded no benefit beyond run-to-run noise. Scene context, not prompt engineering, is the more reliable lever for grounding VLM size estimates in visual evidence.
