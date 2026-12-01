---
title: "Towards Computational Provenance: Carrying Causal-State Evidence in Generated Text"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.16868"
tags: ["计算溯源", "因果状态证据", "生成文本"]
---

# Towards Computational Provenance: Carrying Causal-State Evidence in Generated Text

研究生成文本能否携带内部因果状态证据，在两类受控架构上128对测试全部通过，可从文本检测已认证内部状态。

[阅读原文](https://arxiv.org/abs/2608.16868)

## 内容

arXiv:2608.16868v2 Announce Type: replace-cross
Abstract: A language model's output does not by itself provide verifiable evidence about the internal computation that produced it. We study computational provenance: whether generated text can carry detectable evidence of which causally relevant internal state occurred. We test a bounded form of this idea in two controlled architectures: a modular feed-forward neural network and a transformer-based model. Both architectures are trained on the same arithmetic task with a mandatory pathway through two discrete intermediate states, allowing different internal paths to produce the same answer. We deliberately switch between these paths, authenticate the state actually used, and let that verified state determine a subtle statistical pattern in the generated text that can later be detected. The feed-forward and transformer systems each passed all 128 matched pairs in both their public and separately sealed protected end-to-end evaluations, with the detector recovering the signal associated with the authenticated internal state. The required causal computation also reproduced across five independently trained feed-forward models and three independently trained transformers. In a separate answer-only transformer experiment, our linear probes did not recover a naturally learned intermediate state. These results provide a controlled proof of concept that information about a verified, causally relevant internal state can be preserved in generated text even when the answer is unchanged.
