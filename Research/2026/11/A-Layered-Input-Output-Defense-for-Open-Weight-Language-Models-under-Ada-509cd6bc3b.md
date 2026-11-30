---
title: "A Layered Input-Output Defense for Open-Weight Language Models under Adaptive Jailbreak Attack"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35031"
tags: ["越狱防御", "开放权重", "自适应攻击"]
---

# A Layered Input-Output Defense for Open-Weight Language Models under Adaptive Jailbreak Attack

比较开放权重模型的无训练越狱防御，提出输入输出分层防御，自适应攻击仍达45%。

[阅读原文](https://arxiv.org/abs/2611.35031)

## 内容

arXiv:2611.35031v1 Announce Type: cross
Abstract: Defenses that rewrite a language model's prompt or check its response are cheap and usually evaluated against a fixed set of attack prompts. That leaves out the attacker who tries again. We compare training-free defenses on two open-weight models under a fixed benchmark and under an attacker allowed ten attempts. Attack success rises by 8 to 40 percentage points once the attacker may try again, so a fixed benchmark overstates what these defenses provide, and on one model it ranks two of them in the wrong order. On Qwen, most of that rise remains when the attacker never sees the responses. We also combine existing input and output defenses into a layered defense that hardens every request and checks every response before release. It records the lowest attack success on both models and leaves refusal of unsafe requests unchanged, though false refusal rises by 10 to 18 points. An adaptive attacker still defeats it on up to 45.0% of behaviors. We release 664 attacks that succeeded against defended models.
