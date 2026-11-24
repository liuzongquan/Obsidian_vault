---
title: "RALC: Risk-Controlled Local Adoption of Segmentation Updates with Few Calibration Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28122"
tags: ["RALC", "风险控制", "分割更新"]
---

# RALC: Risk-Controlled Local Adoption of Segmentation Updates with Few Calibration Images

用少量校准图像局部采纳分割更新并控制风险，恶劣场景mIoU提升1.89-3.19点。

[阅读原文](https://arxiv.org/abs/2611.28122)

## 内容

arXiv:2611.28122v1 Announce Type: new
Abstract: Fine-tuning a road-scene segmenter for rain and nighttime driving can introduce errors on normal daytime images. With few labeled normal images for calibration, a whole-image risk check may reject changes that would pass if adopted locally. Risk-Controlled Adoption of Label Changes (RALC) selects local changes from a fixed model update, using confidence differences and an image score to form nested candidates. On each normal calibration image, RALC measures how many more errors each candidate makes than the original model, assigning zero loss when errors stay the same or fall. At test time, each replacement can add at most one error, so the replacement count bounds the net increase without test labels. RALC combines this candidate-dependent bound with recorded calibration losses to select the largest set that passes the risk check. If the models and adoption rules are fixed before calibration and normal calibration and test images are exchangeable, the expected per-image loss stays within budget. On held-out BDD100K, we evaluated three weight-interpolated updates with 10 additional normal images per calibration draw. At a common fixed budget, adverse-scene mIoU was 1.89--3.19 percentage points higher with RALC than with whole-image adoption, while measured mean normal loss was also higher. After matching this loss post hoc at 1,000 pixels per image, RALC still led by 1.135--2.428 points. Selecting changes in $8\times8$-pixel cells recovered 93--98% of this advantage. With 250 calibration images at the original budget, both rules adopted all three updates in full.
