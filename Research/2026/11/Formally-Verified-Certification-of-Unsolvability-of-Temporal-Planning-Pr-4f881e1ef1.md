---
title: "Formally Verified Certification of Unsolvability of Temporal Planning Problems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.10189"
tags: ["时序规划", "Isabelle/HOL", "形式化验证"]
---

# Formally Verified Certification of Unsolvability of Temporal Planning Problems

将时序规划编码为时间自动机网络，并在Isabelle/HOL中形式化验证不可解性证书。

[阅读原文](https://arxiv.org/abs/2510.10189)

## 内容

arXiv:2510.10189v3 Announce Type: replace-cross
Abstract: We present an approach to unsolvability certification of temporal planning. Our approach is based on encoding the planning problem into a network of timed automata, and then using an efficient model checker on the network followed by a certificate checker to certify the output of the model checker. Our approach prioritises trustworthiness of the certification: we formally verify our implementation of the encoding to timed automata using the theorem prover Isabelle/HOL and we use an existing certificate checker (also formally verified in Isabelle/HOL) to certify the model checking result.
