---
title: "Mult-Domain Discrete Graph Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38253"
tags: ["多域图生成", "DiG2", "流匹配"]
---

# Mult-Domain Discrete Graph Generation

提出多域图生成设置与DiG2桥接离散路径流匹配模型，各测试域采样准确率不低于85%且避免模式坍缩。

[阅读原文](https://arxiv.org/abs/2611.38253)

## 内容

arXiv:2611.38253v1 Announce Type: cross
Abstract: Current graph generative models are overwhelmingly trained on a single input distribution and then sampled to reproduce it. In this work, we propose extending graph generation into multiple structural domains. Under our proposed multi-domain setting, existing single-domain models, even when given a domain label, sample every domain from a single shared internal distribution. In preliminary benchmarking, we demonstrate the existing model paradigm fails, even when state-of-the-art models are trained with multi-domain awareness. To address this, we propose Discrete-interpolative Graph Generation or DiG$^{2}$, a graph flow-matching model specially-designed to internalize domain-conditioning along a bridged discrete path. Benchmarking demonstrates that DiG$^{2}$ achieves at least $85\%$ sampling accuracy across all tested domains, while current domain-conditioned models suffer mode-collapse. Additionally, of the domain-conditioned generators we test, only DiG$^{2}$'s embedding blend moves molecular properties monotonically from QM9 to ZINC at fixed size and extends past the ZINC row. This interpolation mechanism uncovers targeted molecule generation for achieving comparable performance relative to model $38$ times larger. Source Code: https://github.com/revolins/DiG2
