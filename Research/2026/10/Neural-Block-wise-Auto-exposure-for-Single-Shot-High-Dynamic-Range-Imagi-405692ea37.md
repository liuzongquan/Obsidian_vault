---
title: "Neural Block-wise Auto-exposure for Single-Shot High Dynamic Range Imaging"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18733"
tags: ["块级自动曝光", "HDR成像", "raw图像"]
---

# Neural Block-wise Auto-exposure for Single-Shot High Dynamic Range Imaging

提出神经块级自动曝光算法，用raw临时图像更准确学习分块曝光时间缓解伪影。

[阅读原文](https://arxiv.org/abs/2610.18733)

## 内容

arXiv:2610.18733v1 Announce Type: new
Abstract: Block-wise varying exposures are effective for cap- turing appearance of a real-world high dynamic range (HDR) scene via a single-shot. However, brightness order reversal (BOR) artifacts, blocking artifacts and loss of details in highlight/shadow regions are possible issues for block-wise varying exposures. In this paper, a novel neural block-wise auto-exposure algorithm is proposed to address the issues. The proposed algorithm maps a temporary image and its exposure time to the exposure times of all non-overlapping 16 X 16 blocks. The temporary image can be either an sRGB or a raw image. Although the sRGB image is widely adopted in existing auto-exposure algorithms, exposure times of blocks in the highlight and shadow regions might not be accurately learned due to the limited radiance measurement capability of the sRGB image. This paper thus also explores the feasibility of temporary image as a raw image. Due to the better radiance measurement capability of the raw image, the exposure times of blocks are learned more accurately, and more details in the highlight/shadow regions of the real-world HDR scene are captured by the resultant HDR imaging system. Experiment results validate the proposed neural block-wise auto-exposure algorithm.
