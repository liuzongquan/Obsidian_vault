---
title: "Verifying Before Enhancing: Target Evidence Chain Verification for Infrared Small Target Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25724"
tags: ["VBE-UNet", "红外小目标", "证据链"]
---

# Verifying Before Enhancing: Target Evidence Chain Verification for Infrared Small Target Detection

提出VBE-UNet证据链验证网络，用反事实背景解释与联合证据验证提升红外小目标检测。

[阅读原文](https://arxiv.org/abs/2611.25724)

## 内容

arXiv:2611.25724v1 Announce Type: cross
Abstract: Infrared small target detection is essential for early warning, surveillance, remote sensing, and space-based target perception. However, infrared small targets are typically tiny, weakly textured, and boundary-blurred, making them difficult to distinguish from complex backgrounds. Moreover, target-like background structures can produce salient responses across multiple scales, making response strength alone insufficient for reliable target discrimination. To address this challenge, we propose VBE-UNet, a Target Evidence Chain Verification Network that assesses candidate reliability beyond response magnitude through complementary evidence cues. Specifically, counterfactual background explanation models local target evidence, while joint evidence verification integrates cross-scale support and perturbation-based contribution verification to guide feature recomposition. The resulting reliability estimates guide selective feature refinement, promoting target-relevant responses while reducing unsupported background activations. Extensive experiments on IRSTD-1K, NUDT-SIRST, and NUAA-SIRST demonstrate that VBE-UNet achieves superior detection accuracy and lower false-alarm rates compared with state-of-the-art methods. Ablation studies and evidence reliability analysis further validate the effectiveness of the proposed verification framework.
