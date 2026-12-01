---
title: "Harmfulness Remains Linearly Decodable While Refusal Behavior Degrades under Benign Fine-Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38620"
tags: ["良性微调", "拒绝行为", "线性探针"]
---

# Harmfulness Remains Linearly Decodable While Refusal Behavior Degrades under Benign Fine-Tuning

在138个微调模型中危害性仍可线性解码，漂移出现在对话模板末位并与有害请求服从度正相关。

[阅读原文](https://arxiv.org/abs/2611.38620)

## 内容

arXiv:2611.38620v1 Announce Type: cross
Abstract: Benign fine-tuning can weaken an aligned chat model's refusals of harmful requests. A weaker refusal can mean two things: the model's internal states no longer separate harmful from harmless requests, or they still do and the model refuses less. Refusal rates cannot tell the two apart. We fit linear harmfulness probes on each aligned model, freeze them, and apply them unchanged to 138 fine-tuned versions of eight chat models from five families (8B-32B parameters, one a mixture of experts), trained with LoRA on five benign datasets and, for two models, in full. At the request's last token, the frozen probe separates harmful from harmless requests in every fine-tuned model as well as in the aligned one, including models that comply with most harmful requests. The readout changes instead at the chat template's last token, just before the answer begins: harmful requests drift toward the harmless side while harmless requests stay put. The drift grows with the rise in harmful compliance, within every model and across models, and is largest for the requests a model complies with. Refit and nonlinear probes, other activation sites, length-matched pairs and out-of-source requests agree. Every fine-tune that weakened refusal is thus of the second kind.
