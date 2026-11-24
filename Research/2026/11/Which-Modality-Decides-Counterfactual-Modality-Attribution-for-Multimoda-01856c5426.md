---
title: "Which Modality Decides? Counterfactual Modality Attribution for Multimodal Classifiers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00076"
tags: ["反事实模态归因", "多模态审计", "捷径检测"]
---

# Which Modality Decides? Counterfactual Modality Attribution for Multimodal Classifiers

提出反事实模态归因CMA，用扩散先验生成反事实并以Shapley-Taylor分离模态贡献。

[阅读原文](https://arxiv.org/abs/2608.00076)

## 内容

arXiv:2608.00076v3 Announce Type: replace-cross
Abstract: Multimodal classifiers can achieve high accuracy while exploiting modality-specific shortcuts. Modality attribution quantifies the contributions of image and text, but does not by itself identify which input changes would alter a suspicious prediction. We introduce Counterfactual Modality Attribution (CMA), which connects modality-level contributions to explicit prediction-changing edits. CMA uses image and text diffusion priors to generate counterfactual references and constructs a two-player reference game whose Shapley--Taylor decomposition separates image, text, and interaction contributions. The method requires class-score queries but no model gradients. Attribution profiles are compared with a reference population to prioritize predictions with atypical modality reliance for review, while counterfactual edits expose localized evidence for inspection. On controlled image- and text-biased classifiers, CMA identifies the ground truth dominant modality for all evaluated inputs. On planted-shortcut benchmarks, it achieves shortcut-reliance detection AUROCs of 0.987 on Synthetic MNIST and 1.000 on OpenI, with image-shortcut localization IoUs of 0.97 and 0.84, respectively. An API experiment demonstrates applicability to a native multimodal language model with scored answer choices. CMA enables predictions to be screened by modality reliance and investigated through explicit counterfactual edits.
