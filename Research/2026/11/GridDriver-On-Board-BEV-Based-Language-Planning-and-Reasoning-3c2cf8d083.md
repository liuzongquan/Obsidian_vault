---
title: "GridDriver: On-Board BEV-Based Language Planning and Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21924"
tags: ["GridDriver", "BEV", "车载规划"]
---

# GridDriver: On-Board BEV-Based Language Planning and Reasoning

提出BEV条件LLM驾驶框架GridDriver，NAVSIM PDMS 87.9%，车载ROS 2流程单次规划延迟32.7毫秒。

[阅读原文](https://arxiv.org/abs/2611.21924)

## 内容

arXiv:2611.21924v1 Announce Type: new
Abstract: Bird's-Eye-View (BEV)-conditioned large language models (LLMs) enable language-interactive driving, but onboard deployment requires efficient perception and continuous planning alongside autoregressive language generation. We present GridDriver, an efficient BEV-conditioned LLM framework combining trajectory prediction, structured driving indicators, natural-language navigation, driving explanations, and scene question answering. Lightweight spatio-temporal BEV perception and spatially structured tokens provide scene context to a shared LLM, while frame-wise scheduling interleaves trajectory prediction with asynchronous language generation. GridDriver achieves competitive performance on public benchmarks, reaching 87.9% PDMS on NAVSIM and 57.6% accuracy on nuScenes-QA with a shared planning and QA checkpoint. Spatial representation analyses demonstrate improved geometric information retention and trajectory prediction compared with Q-Former compression. The system achieves 32.7 ms standalone planning latency and 9.4 plans/s in an onboard ROS 2 pipeline. We further evaluate planning on our own data recordings and demonstrate open-loop onboard operation on a research vehicle. Across public benchmarks and real-world evaluations, we identify strengths and limitations of the BEV-based approach.
