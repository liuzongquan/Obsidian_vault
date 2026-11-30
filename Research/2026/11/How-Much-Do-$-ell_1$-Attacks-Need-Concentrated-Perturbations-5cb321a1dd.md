---
title: "How Much Do $\\ell_1$ Attacks Need Concentrated Perturbations?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.27773"
tags: ["ℓ1攻击", "扰动集中", "对抗鲁棒性"]
---

# How Much Do $\ell_1$ Attacks Need Concentrated Perturbations?

研究ℓ1对抗攻击的成功是否依赖大坐标扰动，加入逐坐标上限后中位攻击成功率仍保留97%，但峰值幅度下降约80%。

[阅读原文](https://arxiv.org/abs/2610.27773)

## 内容

arXiv:2610.27773v2 Announce Type: replace-cross
Abstract: A global $\ell\_1$ budget limits how much an adversary may change an image, not how that change is distributed. We ask how much of an $\ell\_1$ attack's observed success remains when large coordinate changes are restricted. We add a per-coordinate cap to the budget, enforce the joint constraint by exact in-loop projection, and sweep the cap for APGD-$\ell\_1$, SLIDE, and FMN-$\ell\_1$ without altering their objectives. Across 18 standard-model settings, caps of at most $32/255$ retain a median $97\%$ of attack success relative to each method's native uncapped baseline, while median peak magnitude falls by $80\%$ and median effective support nearly triples. At matched realized $\ell\_1$, capped perturbations remain structurally distinct; separate ImageNet comparisons also show lower LPIPS and DISTS at selected caps. Direct in-loop constrained optimization preserves up to $88$ percentage points more attack success than post-hoc clipping, highlighting the importance of constraint enforcement. Suitable caps nevertheless vary across attacks and models, and adversarially trained classifiers exhibit more heterogeneous concentration sensitivity. These results establish perturbation concentration as a complementary, model- and attack-dependent axis of $\ell\_1$ attack evaluation.
