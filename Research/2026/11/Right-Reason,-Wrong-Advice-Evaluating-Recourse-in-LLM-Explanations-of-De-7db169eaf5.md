---
title: "Right Reason, Wrong Advice: Evaluating Recourse in LLM Explanations of Denied Requests"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21545"
tags: ["追索有效性", "拒绝解释", "规则系统"]
---

# Right Reason, Wrong Advice: Evaluating Recourse in LLM Explanations of Denied Requests

提出追索有效性指标，发现七类规则系统中单一正确理由常无法让人改变后获批，20个LLM均难识别。

[阅读原文](https://arxiv.org/abs/2611.21545)

## 内容

arXiv:2611.21545v1 Announce Type: cross
Abstract: Language models increasingly write the explanations people receive when a rule system denies their request. If several rules deny the request independently, an explanation can name a true reason and still leave the person denied after they fix it. We call the missing property recourse validity: changing what the explanation cites, without changing what was asked for, can flip the decision. We compute it exactly, and a hitting-set argument predicts from the policy alone when a correct reason fails. In six of seven rule systems ported from access control and US benefit eligibility, a single correct reason almost never gives recourse when several reasons apply. Across 20 LLMs, checks of whether the cited reasons are correct, computed or asked of an LLM judge, are close to chance at spotting this failure, as the argument predicts. A strong judge asked whether acting on the explanation would work does spot it. Stronger and reasoning models do better but still fail on many denials with four or more independent reasons. Asking for every rule helps every open model with room to improve. Explanations of eligibility decisions should be built from the decision function and judged by whether acting on them works.
