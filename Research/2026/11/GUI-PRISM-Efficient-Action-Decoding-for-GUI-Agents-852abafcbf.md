---
title: "GUI-PRISM: Efficient Action Decoding for GUI Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32097"
tags: ["GUI-PRISM", "GUI Agent", "3.8倍加速"]
---

# GUI-PRISM: Efficient Action Decoding for GUI Agents

GUI-PRISM用混合动作解码直接预测动作类型与参数，ScreenSpot-v2达95.1%并提速3.8倍。

[阅读原文](https://arxiv.org/abs/2611.32097)

## 内容

arXiv:2611.32097v1 Announce Type: new
Abstract: Graphical user interface (GUI) agents translate screenshots and user instructions into executable actions. Most existing approaches rely on vision-language models to generate actions as text, often leading to substantial inference latency due to autoregressive decoding. To address this inefficiency, we propose GUI-PRISM, a hybrid action decoder that directly predicts action types and structured arguments while retaining language generation for open-ended text. Unlike existing spatial decoding methods that primarily focus on target localization, GUI-PRISM extends direct prediction to action types and their associated arguments, enabling complete GUI action prediction. Specifically, GUI-PRISM employs field-specific queries to extract action-relevant semantic and spatial information from a shared multimodal feature bank. It further models dependencies among action components through conditional queries. Gated residual cross-attention refines these predictions using fine-grained multimodal information. GUI-PRISM achieves 95.1\% accuracy on ScreenSpot-v2, outperforming the strongest head-based spatial decoding method by 2.0 percentage points while delivering a 3.8$\times$ inference speedup over the baseline. On AndroidControl-v2 and MM-Mind2Web-v2, it improves complete-action accuracy by 4.8 and 0.7 percentage points while achieving 2.7$\times$ and 3.9$\times$ inference speedups over the baseline, respectively. Our code is available on our project page.
