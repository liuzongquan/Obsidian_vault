---
title: "On the Monitorability of Natural Language Autoencoders through the Lens of Emergent Communication"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.18727"
tags: ["NLA可监控性", "激活解释", "Qwen2.5-7B"]
---

# On the Monitorability of Natural Language Autoencoders through the Lens of Emergent Communication

证明重构分数无法认证NLA解释的可监控性，直接评测显示监控者难以区分真实与近似虚假解释。

[阅读原文](https://arxiv.org/abs/2610.18727)

## 内容

arXiv:2610.18727v5 Announce Type: replace-cross
Abstract: Natural Language Autoencoders (NLAs) pair an Activation Verbaliser (AV), which writes an English explanation of a monitored language model's activation, with an Activation Reconstructor (AR), which maps the explanation back. Their value for oversight depends on whether a monitor reading the explanations can tell a true account of the monitored model from a false one, yet NLAs are evaluated by how well explanations reconstruct the activations. We prove that no reconstruction score can certify this: reconstruction is blind to the convention that assigns meanings to words, whereas monitorability depends on it. We therefore evaluate monitorability directly: monitors reading the activation, a reader's text or the transcript rank a true account against closely matched false ones, and each is scored by its gain over a shuffled-evidence floor. Framing NLA training as a generative referential game and oversight as a discriminative one, we predict that explanations let a listener identify which activation they describe but not discriminate its true account from closely matched false ones. On two monitored models, Qwen2.5-7B and Gemma-3-12B, and for truths that the conversation settles, monitors reading NLA explanations pick out the right conversation but barely separate the true account from fluent rivals, while a monitor reading the transcript almost always does, and private conventions between AV and AR do not explain the gap. For a truth about the model's own processing, whether a hint in the prompt caused its answer, a linear probe finds the information in the activation, but monitors reading the explanations recover little of it. Replacing the explanation by the logit lens or an Activation Oracle does not close either gap, which makes our protocol a first step towards a benchmark of the monitorability of readers of activations.
