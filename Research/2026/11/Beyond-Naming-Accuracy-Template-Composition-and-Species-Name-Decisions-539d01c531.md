---
title: "Beyond Naming Accuracy: Template Composition and Species-Name Decisions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30642"
tags: ["BioCLIP", "模板组合", "物种分类"]
---

# Beyond Naming Accuracy: Template Composition and Species-Name Decisions

研究物种分类器对提示模板措辞的敏感性，发现四模板子集可逆转BioCLIP2与BioCLIP2.5排序。

[阅读原文](https://arxiv.org/abs/2611.30642)

## 内容

arXiv:2611.30642v1 Announce Type: new
Abstract: Vision-language classifiers identify species by matching images to text prompts containing species names. BioCLIP2 changes its predicted species less often than BioCLIP 2.5 Huge across four photographic templates, but the ranking reverses across a bank of 80 templates. This comparison leaves open whether the reversal depends on the number of templates or their wording. We hold the count at four and compare the classifiers on every four-template subset of the 80-template bank and of a second pool of 24 reviewed photographic templates, keeping images and candidate names fixed. Huge is more consistent across the reviewed pool as a whole, yet 19.09% of its four-template subsets favor Bio-CLIP2 on iWildCam and 5.10% do so on Rare Species. We then test whether both rankings hold on 5,487 frames from previously unused iWildCam sequences. Among 4,356 subsets containing two photo and two photograph templates, simultaneous 95% intervals support lower disagreement for Huge in 1,526 subsets and for BioCLIP2 in 43. Even with the same prompt count and noun mixture, the choice of sentences can determine which classifier appears more consistent.
