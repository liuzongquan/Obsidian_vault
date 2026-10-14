---
title: "A Few Steps Further: Why Defenses Against Malicious Finetuning Erode Under Continued Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.14605"
tags: ["恶意微调防御", "持续训练", "对齐鲁棒性"]
---

# A Few Steps Further: Why Defenses Against Malicious Finetuning Erode Under Continued Training

系统检验15种恶意微调防御，发现6种代表性防御在继续有害微调3轮后72次运行均比发布时更有害，表明当前防护不耐受持续训练。

[阅读原文](https://arxiv.org/abs/2605.14605)

## 内容

arXiv:2605.14605v4 Announce Type: replace-cross
Abstract: Model providers increasingly release the weights of large language models. Although these models are safety-aligned before release, their safeguards can often be removed by fine-tuning on harmful data. A growing class of defenses aims to make alignment robust to such malicious fine-tuning, but these defenses are typically evaluated against attacks with a fixed training budget, even though an attacker who holds the weights can simply train for longer. We ask whether current defenses withstand this simplest escalation. Surveying fifteen recent defenses, we find that they share a common weakness: each is built around a limited model of the attacker, such as a bounded perturbation, a short simulated attack, or a trained link between harmful and benign behavior, and nothing enforces that protection once the weights are released. We then test six representative defenses on four open-weight models by continuing the same harmful-only fine-tuning attack for three epochs and measuring harmfulness and capability along the way. In all 72 defended runs, the model is more harmful at the end of training than at release, and on Llama-3.1 at the highest learning rate the defended models end almost as harmful as the undefended one. The defenses are not equally weak: one defense kept harmfulness low on one model, and some attacks recovered harmfulness only at the cost of general capability. Current defenses can delay or disrupt malicious fine-tuning, but in most cases their measured resistance does not persist under continued training, and they should not yet be treated as durable protection.
