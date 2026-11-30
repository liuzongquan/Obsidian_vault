---
title: "MissingBench-Verified: Vision-Language Models Often Report a Removed Essential Part as Visible"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.18673"
tags: ["MissingBench", "VLM评测", "缺失部件"]
---

# MissingBench-Verified: Vision-Language Models Often Report a Removed Essential Part as Visible

构建452张图的缺失部件基准，九个主流VLM在40-70%编辑图上误报被移除部件仍可见。

[阅读原文](https://arxiv.org/abs/2607.18673)

## 内容

arXiv:2607.18673v4 Announce Type: replace
Abstract: Inspection often asks whether a part is absent, whereas vision-language models (VLMs) are mostly evaluated on what is present. We introduce MissingBench-Verified, a benchmark of 452 real photographs in which exactly one functionally essential part of an object has been removed, each paired with its unedited original and verified by three annotators who answer the same question as the models and are not told which images were edited (98% of their individual answers on edited images are correct). Nine widely deployed proprietary and open-weight VLMs identify the removed part as "not visible" on 40-70% of edited images while answering the originals correctly 94-100% of the time; five of the nine are below 50%, and 73 items are missed by all nine. A simulated detector report stating that the part is undetected raises this rate on every model, by more when it arrives after the model has answered than before the question (9 of 9), yet 44-85% of the initial errors remain. An open-ended framing that never names the part gives the same ranking of the five models tested, and independent runs move no model's rate by more than 4 points. Three open-vocabulary detectors queried with the part name separate edited from original images poorly (AUROC <= 0.64). In one open-weight model, Qwen3-VL-8B, a linear probe on the hidden state separates edited from original images at an AUROC of 0.89-0.94 from the second layer on, better than the model's own answer (0.82), although the probe cannot tell the missing part from traces of the edit.
