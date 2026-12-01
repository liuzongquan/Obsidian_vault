---
title: "CrossSwitch: Can Video Generators Combine Evidence Split Across Videos?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39078"
tags: ["CrossSwitch", "跨视频推理", "视频生成"]
---

# CrossSwitch: Can Video Generators Combine Evidence Split Across Videos?

提出CrossSwitch基准，测试视频生成器能否整合两段视频中分裂的证据，并用噪声输入替换诊断复制行为。

[阅读原文](https://arxiv.org/abs/2611.39078)

## 内容

arXiv:2611.39078v1 Announce Type: cross
Abstract: CrossSwitch tests cross-video reasoning in generation: producing a view whose attributes require evidence split across two input videos. Existing generation benchmarks do not directly test this dependence. In our controlled task, one video reveals two cubes' colored patches, another identifies the acting cube, and the output must show the actor's correct patch. Paired interventions test correspondence through shared positions (layout) or simultaneous observations (synchrony). A two-video adaptation of AnyView learns synchrony late under ordinary training. A diagnostic probe shows that diffusion and flow-matching models copy an incorrect answer planted in the noisy input despite conflicting videos. The task then lets us test answer removal through noisy-input swap, midpoint erasure and recoloring. Combined with Min-SNR, noisy-input swap reaches 80.3% paired accuracy after 10,000 updates on fresh scenes at 256 pixels, versus 58.9% for a learning-rate-tuned baseline. Gains hold at a shared learning rate, where midpoint and recoloring perform similarly with Min-SNR. Longer training narrows the swap's advantage. Two blind raters support the combination, but human checks reveal method-dependent scorer errors. Noisy-input swap also improves a real-video test requiring both inputs. CrossSwitch thus enables measurement and diagnosis of cross-video reasoning in generation; answer removal and loss reweighting speed learning by the automatic score, while copying's causal role remains unresolved.
