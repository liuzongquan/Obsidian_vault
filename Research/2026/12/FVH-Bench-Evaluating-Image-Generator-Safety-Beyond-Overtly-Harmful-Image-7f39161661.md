---
title: "FVH-Bench: Evaluating Image Generator Safety Beyond Overtly Harmful Imagery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37722"
tags: ["FVH-Bench", "图像生成安全", "功能性危害"]
---

# FVH-Bench: Evaluating Image Generator Safety Beyond Overtly Harmful Imagery

提出功能视觉危害概念并发布669条提示基准，11个图像生成器极少拒答且常生成可助害内容。

[阅读原文](https://arxiv.org/abs/2610.37722)

## 内容

arXiv:2610.37722v2 Announce Type: replace-cross
Abstract: Modern image generators can produce complex visual artifacts, including diagrams, interfaces, and records that combine text, graphics, and layout to convey detailed information. They may refuse requests for overtly harmful imagery yet still generate artifacts that guide dangerous actions or support deception. We call the risk arising from what such images enable, rather than only what they depict, functional visual harm (FVH). Existing safety benchmarks focus largely on overtly harmful content, such as pornography and graphic violence, leaving image generators' safety alignment against FVH insufficiently evaluated. To address this gap, we introduce FVH-Bench, comprising 669 prompts across five harmful visual functions and ten risk domains. The 11 evaluated image generators rarely refuse these requests and frequently generate artifacts that fulfill the targeted harmful functions. High scores for target harm realization and harmful artifact usability further indicate that these outputs can support the intended harmful purposes. A further analysis finds that existing safety detectors also provide limited coverage of FVH, indicating gaps in their ability to recognize harmful visual functions. Together, these findings show that evaluating image-generator safety alignment requires considering not only what images depict, but also what they may enable.
