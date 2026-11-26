---
title: "Controllable CAD Generation and Interactive Editing of Fluid Rotors"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33617"
tags: ["VaneCraft", "CAD生成", "转子设计"]
---

# Controllable CAD Generation and Interactive Editing of Fluid Rotors

提出智能体驱动的VaneCraft框架，通过子午几何与边界角律加各向异性PDE实现转子CAD生成、逆向恢复与编辑。

[阅读原文](https://arxiv.org/abs/2611.33617)

## 内容

arXiv:2611.33617v1 Announce Type: new
Abstract: Computer-aided design (CAD) provides the geometric foundation for rotors in fluid rotating machinery. However, creating models for different rotors requires different modeling processes, making it difficult to control geometry through design intent and reuse existing models. We introduce VaneCraft, an agent-driven framework for rotor generation, inverse recovery, and editing through a unified analytical representation. The agent interprets design requests and invokes geometric modeling operations. The representation defines geometric controls through meridional geometry and independent boundary angle laws. An anisotropic partial differential equation (PDE) maps these controls to the blade surfaces. Geometric parameter correction (GPC) uses a joint geometric encoder and a parameter decoder to refine controls initialized from rotor category and dimensions. Inverse recovery maps existing CAD to the same geometric controls for reconstruction and continued editing. Experiments demonstrate that VaneCraft supports anisotropy control and parameter editing and outperforms representative baselines in rotor CAD generation tasks. Project page is available on \href{https://github.com/shenchen333/vanecraft}{GitHub}.
