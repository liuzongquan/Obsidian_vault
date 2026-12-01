---
title: "Shortcut or Overlap? Separating Demographic Reliance from Genuine Biology in Medical Vision Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38022"
tags: ["人口属性捷径", "医学基础模型", "AUC审计"]
---

# Shortcut or Overlap? Separating Demographic Reliance from Genuine Biology in Medical Vision Foundation Models

提出年龄性别匹配检验，区分医学基础模型对人口属性的捷径依赖与真实生物学信号，并验证六个模型。

[阅读原文](https://arxiv.org/abs/2611.38022)

## 内容

arXiv:2611.38022v1 Announce Type: cross
Abstract: If age and sex are removed from a medical foundation model's features, its disease predictions usually get worse. This drop has two very different explanations. The model may use age or sex as a shortcut, which is a fairness problem. Alternatively, the disease may change the image in the same way that aging does, as glaucoma and aging both change the optic disc, which is sound biology. Standard erasure analyses cannot tell these apart. We propose a test that can. It compares diseased and healthy patients of the same age and sex, so that demographics no longer predict the diagnosis, and asks whether removing age and sex from the features still hurts. A control that removes randomly reassigned demographics calibrates the answer. In experiments with known answers, the test ignores age confounding that we add to a dataset and detects disease signal that we plant along the age direction. We apply it to six foundation models on retinal photographs and chest radiographs. After matching on age and sex, no measured cost exceeds the test's resolution of 0.005 AUC, so each is best explained as a shortcut. On PAPILA, removing age and sex costs up to 0.09 AUC, and the cost is no longer detectable after matching 79 pairs on age. On ODIR-5K and for cardiomegaly, matching on age leaves a residual that disappears once sex is matched as well. Fine-tuning can deepen a shortcut: on PAPILA it leaves AUC unchanged yet nearly doubles how strongly the glaucoma score tracks age in healthy eyes.
