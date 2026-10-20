---
title: "Stable Signer V3: 4D Deformable Primitive Splatting Is All You Need for Sign Language Production"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24926"
tags: ["手语虚拟人", "4D泼溅", "面部表情"]
---

# Stable Signer V3: 4D Deformable Primitive Splatting Is All You Need for Sign Language Production

提出基于4D可形变图元泼溅的手语虚拟人系统，面部几何误差降71.4%、身体边界误差降35.1%。

[阅读原文](https://arxiv.org/abs/2610.24926)

## 内容

arXiv:2610.24926v1 Announce Type: cross
Abstract: We present Stable Signer V3, an interactive high-resolution sign language avatar system built on 4D Deformable Primitive Splatting. It addresses three limitations of existing avatars: restricted facial expression, inaccurate identity-specific body deformation, and loss of fine appearance details. Shared Face Primitive Splatting adds transferable superquadric primitives for richer expression control; Test-Time Body Primitive Splatting learns an identity-specific virtual muscle layer for more faithful motion; and Test-Time Tunneling Super-Resolution uses TunnelingNet to recover identity-specific high-resolution details. Both test-time modules are optimized once per signer identity; inference then runs entirely from the stored identity parameters. Together, they reduce facial geometry error by 71.4%, body-boundary error by 35.1% across ten identities, and high-resolution RGB reconstruction error by 24.2% on held-out evaluations, while retaining interactive streaming.
