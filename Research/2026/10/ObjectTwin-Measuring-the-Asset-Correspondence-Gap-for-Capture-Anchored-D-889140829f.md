---
title: "ObjectTwin: Measuring the Asset Correspondence Gap for Capture-Anchored Digital Twins"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35904"
tags: ["ObjectTwin", "数字孪生", "资产对应"]
---

# ObjectTwin: Measuring the Asset Correspondence Gap for Capture-Anchored Digital Twins

提出扫描锚定测量协议ObjectTwin，量化生成网格替换对象后的资产对应差距。

[阅读原文](https://arxiv.org/abs/2610.35904)

## 内容

arXiv:2610.35904v1 Announce Type: new
Abstract: Object-wise reconstruction increasingly inserts generated meshes into captured scenes as editable proxies for observed objects. This use creates a requirement absent from isolated-asset scores and pose estimates: at the captured metric state, the proxy should reproduce calibrated observations of the same instance. We present ObjectTwin, a scan-grounded measurement protocol that freezes the instance, cameras, scan-projected support and recorded depth, metric anchor, and evaluation denominator, then replaces only the object representation. The resulting asset correspondence gap measures lost observation agreement relative to scan-derived visible geometry without treating the scan as complete physical ground truth. Across two indoor RGB-D capture domains and two generation backends, visible, anchored generated assets lose 0.302-0.497 MaskIoU under this replacement. Every tested scene-level estimate is positive, while same-input generator preference reverses across capture domains. Coverage and overlap-depth analyses locate disagreement in both visible support and surface placement; the evaluated conservative pose refinement does not systematically recover it. These results establish capture correspondence as a separately measurable interface between generated-asset quality and stronger physical or task-level evaluation.
