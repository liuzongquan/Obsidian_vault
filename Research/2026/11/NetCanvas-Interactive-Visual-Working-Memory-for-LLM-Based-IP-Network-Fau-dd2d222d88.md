---
title: "NetCanvas: Interactive Visual Working Memory for LLM-Based IP Network Fault Localization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34951"
tags: ["NetCanvas", "故障定位", "可视化工作记忆"]
---

# NetCanvas: Interactive Visual Working Memory for LLM-Based IP Network Fault Localization

提出NetCanvas，将CLI探测结果同步渲染为交互式拓扑图像作为Agent工作记忆，在CTBench故障定位子集优于纯文本基线。

[阅读原文](https://arxiv.org/abs/2611.34951)

## 内容

arXiv:2611.34951v1 Announce Type: cross
Abstract: Cross-device IP network fault localization requires large language model (LLM) agents to maintain topology understanding across multi-device, multi-path scenarios. However, mainstream agents keep command-line interface (CLI) output in textual context, so spatial relations such as device adjacency, path forks, and regional hierarchy must be repeatedly reconstructed from scattered text - a failure mode we call topology amnesia. We propose NetCanvas, an interactive visual runtime that maintains Interactive Visual Working Memory as probe-synchronized topology images in the agent's context. Through a Probe -> Ingest -> Render -> Act loop, NetCanvas converts CLI observations into an interactive visual topology that updates synchronously with probing. On the CTBench fault localization subset, the interactive visual chain significantly outperforms text-only and structured-graph baselines with fewer average probing steps, and the advantage persists under an additional multimodal LLM backbone. Ablations further attribute the benefit to two sources: probe-synchronized interactive views (vs. one-shot static global snapshots) and domain-aligned layouts (vs. generic force-directed layouts).
