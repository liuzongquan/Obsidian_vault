---
title: "On the Monitorability of Natural Language Autoencoders through the Lens of Emergent Communication"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.18727"
tags: ["自然语言自编码器", "可监控性", "激活解释"]
---

# On the Monitorability of Natural Language Autoencoders through the Lens of Emergent Communication

从涌现通信视角评估自然语言自编码器可监控性，发现解释能让监控者定位对话但难以区分真假账户。

[阅读原文](https://arxiv.org/abs/2610.18727)

## 内容

arXiv:2610.18727v4 Announce Type: replace-cross
Abstract: Natural Language Autoencoders (NLAs) consist of an Activation Verbaliser (AV) that writes an English explanation of a monitored language model's activation, and an Activation Reconstructor (AR) that maps the explanation back. Their value for oversight depends on whether a monitor reading NLA explanations can tell a true account of the monitored model from a false one. Yet prior work evaluates NLAs by how well explanations reconstruct the activations. We show with an information-theoretic analysis that no reconstruction score audit can settle the question, and we propose to evaluate monitorability directly: monitors reading the activation, the NLA explanation or the transcript rank a true account against closely matched false ones, and each monitor is scored by how much its evidence improves on a shuffled-evidence floor. Framing NLA training as a generative referential game and oversight as a discriminative one, we predict that NLA explanations let a listener identify which activation they describe among others, but not discriminate that activation's true account from closely matched false ones, since training never asks explanations to rule things out. We test this prediction in two settings. For truths that the monitored conversation settles, monitors reading NLA explanations pick out the right conversation but barely separate the true account from fluent rivals, while the same kind of monitor reading the transcript almost always does; an AR from another NLA family does no worse, so private conventions between the co-trained AV and AR do not explain the gap. For a truth about the model's own processing, whether a hint in the prompt caused its answer, a linear probe finds the information in the activation, but NLA explanations never mention the hint, and monitors reading them recover little of it once a shortcut through knowledge of the answers is removed.
