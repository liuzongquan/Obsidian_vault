---
title: "ARCH3D: Agentic Reconstruction of hierarCHical 3D building models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36220"
tags: ["ARCH3D", "建筑3D重建", "智能体"]
---

# ARCH3D: Agentic Reconstruction of hierarCHical 3D building models

提出ARCH3D，用AI智能体从照片生成层级化建筑3D模型并迭代精修。

[阅读原文](https://arxiv.org/abs/2611.36220)

## 内容

arXiv:2611.36220v1 Announce Type: cross
Abstract: We introduce ARCH3D, a new method for generating hierarchical geometric 3D models of buildings from photographs using an AI agent. Our work is motivated by the increasing focus on recycling materials and repurposing rather than demolishing buildings. Both recycling and repurposing require semantically rich and geometrically accurate building models to assess the types and quantities of structural elements. Purely visual representations, such as those produced by Neural Radiance Fields (NeRFs) or 3D Gaussian Splatting, and 3D surface reconstructions, such as polygonal meshes produced by methods like NeuS, do not inherently provide this information. Our method uses the agent's ability to interpret photographs and recognize individual objects. The agent also measures building elements using semantic cues from segmentation masks and geometric information from dense COLMAP reconstructions. These measurements and visual observations guide the construction and iterative refinement of the 3D building model. The hierarchical structure of the 3D building produced by our method makes it straightforward to remove or modify attached objects, temporary installations, and interior furnishings. Furthermore, they contain functional elements such as doors and windows. We evaluate our method on diverse building datasets and compare it with existing work. Our ablation study examines how harness control, GPT model variants, and reasoning effort affect reconstruction quality, alongside their time and token costs.
