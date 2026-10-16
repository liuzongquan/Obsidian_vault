---
title: "Strip Convolution and Direction-Aware Exclusion Loss for Oriented Ship Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.27238"
tags: ["C3k2_Strip", "定向舰船检测", "条带卷积"]
---

# Strip Convolution and Direction-Aware Exclusion Loss for Oriented Ship Detection

提出条带卷积与方向感知排除损失，提升定向舰船检测，HRSC2016 mAP50:95提升6.32点。

[阅读原文](https://arxiv.org/abs/2609.27238)

## 内容

arXiv:2609.27238v2 Announce Type: replace
Abstract: Oriented ship detection in very high resolution (VHR) remote sensing imagery remains challenging due to elongated hull geometry and dense target distributions in complex port scenes. Existing methods typically address geometric representation and duplicate suppression separately. To jointly tackle these issues, we propose an oriented ship detector with two complementary components. The C3k2\_Strip module employs orthogonal strip convolutions to better capture elongated hull structures, while the Class-Aware Direction-Aware Exclusion Loss (CA-DAEL) suppresses redundant predictions using class, direction, and confidence cues. Experiments on HRSC2016 and DIOR-R achieve 78.45% and 53.71% mAP50:95, respectively, with only 2.91M parameters. On HRSC2016, the proposed method improves mAP50:95 by 6.32 percentage points over the YOLOv11-OBB baseline, demonstrating its effectiveness for accurate oriented ship detection.
