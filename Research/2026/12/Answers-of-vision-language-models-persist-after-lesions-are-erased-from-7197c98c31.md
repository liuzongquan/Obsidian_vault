---
title: "Answers of vision-language models persist after lesions are erased from medical images: a matched counterfactual evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13006"
tags: ["MedScope-4B", "医学VLM", "反事实评测"]
---

# Answers of vision-language models persist after lesions are erased from medical images: a matched counterfactual evaluation

病灶擦除反事实评测显示医学VLM常报告已移除病灶，MedScope-4B显著降低该持续报告率。

[阅读原文](https://arxiv.org/abs/2611.13006)

## 内容

arXiv:2611.13006v3 Announce Type: replace
Abstract: Medical vision-language models (VLMs) are tested on unaltered images, where a correct answer cannot show use of the image. We erased each lesion by inpainting, made a matched control edit elsewhere and asked one yes/no question per view (507 cases, five public sources). The evidence sensitivity gap (ESG), the share of erased minus control-edited images answered "absent" or referred, is zero for constant answers and pure edit detectors. Nine commercial VLMs, correct on 82.9% to 88.8% of lesion images, reported the finding on 41.1% to 61.6% of 219 erased images (ESG 0.269 to 0.470), 9.0% to 30.9% of 288 lesion-free images and no blank image. MedScope-4B, trained on such views, reported 9.6% (ESG 0.758, 95% CI 0.701 to 0.815) while correct on 84.9%. On a fresh external set it reported 8.3% against 31.5% to 42.3% for three reference models, with fewer lesion images correct (47.6% against 74.1% for gemini-4-argon). On 103 unedited same-patient colonoscopy pairs it showed no advantage (natural ESG 0.243, as for its base model). A post hoc variant also trained on unedited images (MedScope-4B-N) had natural ESG 0.612 at a hospital not used in training, above two reference models but not shown to exceed the third, and reported 22.0% of erased lesions on the fresh external set. On 20 of 36 erasures that specialists accepted, the nine VLMs still reported the finding on 43.3% (95% CI 31.7 to 56.1) and MedScope-4B on 1. Counterfactual training reduced persistence on edited images; unedited pairs beyond colonoscopy are needed.
