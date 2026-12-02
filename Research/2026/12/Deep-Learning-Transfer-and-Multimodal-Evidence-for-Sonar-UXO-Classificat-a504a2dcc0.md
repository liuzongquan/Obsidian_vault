---
title: "Deep Learning Transfer and Multimodal Evidence for Sonar UXO Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02203"
tags: ["声呐分类", "UXO", "CLIP迁移"]
---

# Deep Learning Transfer and Multimodal Evidence for Sonar UXO Classification

评测预训练深度表征向声呐未爆物分类的迁移，CLIP监督读出达到0.882接触级ROC-AUC。

[阅读原文](https://arxiv.org/abs/2612.02203)

## 内容

arXiv:2612.02203v1 Announce Type: new
Abstract: Sonar classification of unexploded ordnance (UXO) requires discrimination between hazardous targets and visually similar clutter under variable viewing conditions. Pretrained deep-learning representations were evaluated for transfer to sonar, together with additional looks and alternative forms of language-model evidence. The development archive contained 1,001 chips from 138 groups. Field evaluation used 316 chips from 41 explicitly typed contacts in the Sequim Bay 2023 survey, including 32 ordnance-containing and nine clutter contacts. With the CLIP visual encoder held fixed, a supervised readout achieved contact-level ROC-AUC 0.882; image-text similarity achieved 0.778. On a fixed 36-contact subset, expected AUC increased from 0.696 with one look to 0.831 with six; five looks retained AUC 0.819. Astra/N4 achieved the highest original direct-LLM AUC, 0.684, among 28 configurations. Across three unchanged image-only runs, substantially more repeatable discrimination was obtained from its debris-observation score than from direct class probabilities: mean AUCs were 0.774 and 0.513, with sample standard deviations of 0.033 and 0.150, respectively. The debris-score direction had been fixed on development data, and contact ordering was also retained across runs. Tutor-student criteria, numerical descriptors, and classifier-assisted dossiers were examined as complementary ways of connecting evidence to decisions. At a budget of 15 investigations, 14 ordnance-containing contacts were recovered by the debris ranking in every run, compared with 15 for frozen CLIP. These findings supported separating structured observation extraction from class-decision modeling and evaluating both discrimination and repeatability in sonar investigation workflows.
