---
title: "SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36784"
tags: ["SciGenesis", "科学仪器仿真", "具身智能"]
---

# SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence

发布SciGenesis，含500个科学仪器可执行资产与基准，评估具身智能操作。

[阅读原文](https://arxiv.org/abs/2611.36784)

## 内容

arXiv:2611.36784v1 Announce Type: cross
Abstract: AI scientists can already search the literature, propose hypotheses and design experiments, yet wet-lab execution still largely depends on human researchers. Embodied agents could take over these complex, repetitive operations, but training them directly on real instruments is risky, making simulation a practical alternative. Existing simulation assets, however, primarily target household settings and lack realistic instrument behavior. To address this critical gap, we present SciGenesis, a library of 500 high-quality scientific instrument assets across five disciplines: general laboratory work, chemistry, biology, medical laboratory science and physics. Each instrument is modeled part by part with live state-driven displays, and its physical and electronic mechanisms are composed following its manual. A shared scientific environment models processes, samples and containers, linking instrument operation to experimental outcomes. Based on these executable assets, we further introduce SciGenesis-Bench to evaluate multimodal LLMs, vision-language-action (VLA) and world-action models (WAM) across visual question answering, closed-loop operation and robot manipulation, in both simulation and real instruments. We find that while leading LLMs read displays and identify next steps well, they often fail to ground controls or blocking evidence and struggle to complete closed-loop procedures safely, whereas manipulation policies trained in SciGenesis transfer reliably to real benches. Code, assets and demos are available at https://rui-li023.github.io/scigenesis-site.
