---
title: "Steering to the Point: Cross-Modal Activation Steering for Few-Shot Adaptation of Promptable Segmentation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35179"
tags: ["CMAS", "跨模态激活引导", "少样本分割"]
---

# Steering to the Point: Cross-Modal Activation Steering for Few-Shot Adaptation of Promptable Segmentation Models

提出跨模态激活引导CMAS，从点击诱导的激活差异导出引导向量，仅五张标注图像即提升最多27.1 Dice点。

[阅读原文](https://arxiv.org/abs/2611.35179)

## 内容

arXiv:2611.35179v2 Announce Type: replace
Abstract: Promptable segmentation models can identify and delineate objects from text descriptions alone. However, even domain-adapted models remain vulnerable to seemingly minor distribution shifts (e.g., different imaging protocols or target structures). We first investigate segmentation errors under such distribution shifts and find that they are often subtle, arising from calibration errors or slight misinterpretations of text prompts. Our analysis shows that, in many cases, a single click is sufficient to correct these errors, demonstrating how cross-modal guidance can overcome limitations of text-only prompting. Based on these observations, we introduce Cross-Modal Activation Steering (CMAS) for few-shot adaptation of promptable segmentation models. Rather than introducing the cost and burden of additional expert clicks at inference time, we derive cross-modal steering vectors from activation differences induced by adding a click to the text prompt. The inference itself remains text-only, and applies the derived steering vectors to the model's activations. With only five annotated images, CMAS improves performance by up to 27.1 Dice points across six datasets compared to text-only inference. We demonstrate that cross-modal steering generalizes across datasets and models, supports bidirectional transfer between text and point prompts, and enables test-time adaptation. Together, these results establish cross-modal steering as a general paradigm for adapting promptable segmentation models without parameter updates.
