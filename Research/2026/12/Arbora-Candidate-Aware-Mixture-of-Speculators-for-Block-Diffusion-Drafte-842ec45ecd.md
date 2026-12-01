---
title: "Arbora: Candidate-Aware Mixture of Speculators for Block Diffusion Drafters"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38735"
tags: ["Arbora", "推测解码", "块扩散草稿"]
---

# Arbora: Candidate-Aware Mixture of Speculators for Block Diffusion Drafters

提出Arbora路径打分与专家混合，在草稿模型冻结条件下平均接受长度提升25.5%、吞吐提升21.6%。

[阅读原文](https://arxiv.org/abs/2611.38735)

## 内容

arXiv:2611.38735v1 Announce Type: new
Abstract: In speculative decoding, a lightweight drafter proposes several future tokens, and the target model verifies them in one pass. Block diffusion drafters such as DFlash2 draft a whole block at once, with several candidates per position, but the target verifies only one path through them. We find that when the target rejects a drafted token, the token it wanted is usually among the candidates but not on this path. We present Arbora, a method that makes better use of these candidates while the trained drafter stays frozen. Where DFlash2 follows only the best next token, Arbora's path scorer ranks whole paths, and the target verifies a tree of the highest-scoring paths in one pass. Arbora experts, small networks on the frozen drafter, form a mixture of speculators and learn different preferences where the drafter gives several candidates close scores. Aggregating their scores re-ranks these candidates, making the correct token more likely to be verified. Adding an expert also lets Arbora learn a new domain online with almost no forgetting. Arbora losslessly raises accept length by 25.5% and throughput by 21.6% over DFlash2 on average, across target sizes and architectures, including GLM-5.3-Flash and MiniMax-M3.1-Flash. Code is available at https://github.com/FutureMLS-Lab/Arbora.
