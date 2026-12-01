---
title: "VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40463"
tags: ["VMEdit", "视频运动编辑", "零样本"]
---

# VMEdit: Zero-Shot Video Motion Editing via Proxy-to-Real Transfer

用3D运动代理渲染学习指令式编辑并跨域对齐，零样本视频运动编辑在自建基准显著领先。

[阅读原文](https://arxiv.org/abs/2611.40463)

## 内容

arXiv:2611.40463v1 Announce Type: cross
Abstract: Instruction-based video motion editing provides an intuitive way to apply precise, language-guided modifications to human actions in a video while preserving the original appearance, scene, and unaffected motion. However, this task remains challenging due to the scarcity of paired real-video editing data. To overcome this bottleneck, we present VMEdit, a zero-shot video motion editing framework that requires neither paired real-video supervision nor a cascaded inference pipeline. Our key idea is to learn instruction-based motion editing on coarse visual proxies rendered from accessible 3D motion pairs, while jointly learning an auxiliary motion-guided video generation task that bridges the proxy and real-video domains. This cross-domain alignment enables the instruction-conditioned editing capability learned on proxies to directly transfer to real videos at inference. To construct accurate proxy editing supervision, we further develop a self-improving annotation agent that combines MLLM visual reasoning with 3D kinematic analysis. On our newly established VMEBench, VMEdit significantly outperforms existing methods in motion editing accuracy while maintaining competitive preservation of visual appearance and unaffected motion. Project page: https://szy-young.github.io/vmedit
