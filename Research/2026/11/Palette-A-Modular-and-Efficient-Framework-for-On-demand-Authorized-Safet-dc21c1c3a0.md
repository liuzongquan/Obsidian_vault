---
title: "Palette: A Modular and Efficient Framework for On-demand Authorized Safety Relaxation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.24154"
tags: ["Palette", "安全放宽", "授权域"]
---

# Palette: A Modular and Efficient Framework for On-demand Authorized Safety Relaxation

提出Palette框架，通过多目标搜索确定拒绝方向并经轻量适配内化，实现授权域按需安全放宽与多域模块化组合。

[阅读原文](https://arxiv.org/abs/2605.24154)

## 内容

arXiv:2605.24154v3 Announce Type: replace
Abstract: Current safety alignment of foundation models largely follows a one-size-fits-all paradigm, applying the same refusal policy across users and contexts. As a result, models may refuse requests that are unsafe for general users but legitimate for authorized professionals, limiting helpfulness in specialized professional settings. Existing approaches either require costly realignment or rely on inference-time steering that suffers from imprecise control and added latency. To this end, we propose Palette, a modular, controllable, and efficient framework that selectively relaxes refusal behavior on authorized target domains while preserving standard safety elsewhere. Our method identifies a refusal direction via multi-objective search and internalizes it into the model through lightweight adaptation. Palette further supports modular composition: it learns domain-specific safety controls independently and composes them through parameter merging, enabling on-demand multi-domain authorization without retraining. Experiments across four safety benchmarks, multiple model variants, and both LLMs and VLMs show that Palette delivers precise safety control without sacrificing general utility, offering a practical path toward foundation models that adapt to diverse professional needs.
