---
title: "Cross-Visibility-Gap Identity Persistence for 4D Scene Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27505"
tags: ["4D场景图", "身份保持", "记忆模块"]
---

# Cross-Visibility-Gap Identity Persistence for 4D Scene Graphs

提出CVG-SGM记忆机制处理可见性间隙后的身份恢复，受控设置重连准确率1.000。

[阅读原文](https://arxiv.org/abs/2610.27505)

## 内容

arXiv:2610.27505v1 Announce Type: cross
Abstract: 4D scene graphs require persistent object identity when an object disappears inside an opaque carrier and later reappears as a fresh detection. When appearance and target-centric motion are unavailable, identity recovery must rely on relational history. We formulate cross-visibility-gap identity persistence as historical-node recovery through a remembered target--carrier binding.
We introduce CVG-SGM, a perception-frontend-compatible transfer--maintain--read memory. Geometry-weighted cross-node interaction transfers target-specific evidence into carrier states, a shared per-node GRU maintains this information during transport, and a two-time readout combines stored carrier--identity compatibility with current detection--carrier geometry to recover the historical identity.
In the controlled one-identity-per-carrier setting, CVG-SGM achieves 1.000 re-link accuracy, compared with 0.570 for both no-memory and parameter-count-matched no-write controls. It also generalizes to scene-disjoint, unseen longer visibility gaps. On real RGB-D/SAM2 feature-level episodes, it correctly re-links 36/36 held-out detections, compared with 28/36 for the strongest fixed carrier--identity control. Counterfactual carrier-memory swaps redirect predictions according to the swapped bindings, supporting the role of stored relational information in identity recovery. The current approach remains limited by shared-carrier identity ambiguity and does not provide end-to-end raw-video re-identification.
