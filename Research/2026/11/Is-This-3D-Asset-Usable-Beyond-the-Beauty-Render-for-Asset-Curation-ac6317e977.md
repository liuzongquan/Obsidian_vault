---
title: "Is This 3D Asset Usable? Beyond the Beauty Render for Asset Curation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04102"
tags: ["3D资产筛选", "诊断渲染", "ViT分类"]
---

# Is This 3D Asset Usable? Beyond the Beauty Render for Asset Curation

提出诊断渲染证据DRE，用对齐的beauty/wireframe/UV视图与冻结ViT分类器判别3D资产可用性。

[阅读原文](https://arxiv.org/abs/2611.04102)

## 内容

arXiv:2611.04102v2 Announce Type: replace
Abstract: Large 3D repositories make it easy to collect assets, but difficult to determine whether they can be reused reliably across scene assembly, editing, rendering, game production, and training-data construction. An asset can look plausible in RGB while hiding disconnected geometry, problematic UV organization, or materials that fail to resolve correctly after import. We introduce Diagnostic Rendered Evidence (DRE): aligned beauty, wireframe, and UV-seam-plus-wireframe views scored by pass-specific frozen ViT classifiers and combined through late fusion. On 1,234 human labeled TexVerse assets, nested grouped evaluation achieves 86.36% balanced accuracy and 88.32% bad-asset recall. On a separate, balanced 764 external reference test, DRE achieved 88.9% balanced reference-label accuracy. Our method requires only an imported asset and renderer-derived evidence, without repository identity, creator, popularity, text, or source metadata at inference. Our results support cross-corpus portability and show that purpose built diagnostic views expose defects that just the beauty views can miss. Webpage: https://rbz-99.github.io/is-this-3d-asset-usable/
