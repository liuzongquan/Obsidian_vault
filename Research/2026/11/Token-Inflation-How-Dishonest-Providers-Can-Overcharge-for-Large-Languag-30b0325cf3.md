---
title: "Token Inflation: How Dishonest Providers Can Overcharge for Large Language Model Usage"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.30040"
tags: ["Token计费", "审计", "隐藏推理"]
---

# Token Inflation: How Dishonest Providers Can Overcharge for Large Language Model Usage

揭示按token计费难以审计，隐藏推理用量可平均虚增1469%而不被检测。

[阅读原文](https://arxiv.org/abs/2605.30040)

## 内容

arXiv:2605.30040v2 Announce Type: replace-cross
Abstract: Per-token billing is now the standard pricing model for commercial large language models (LLMs), so the honesty of reported token counts directly affects what users pay. We show that this kind of billing is hard to audit by design: providers hide the model, the tokenizer, and the execution to protect their IP, mitigate jailbreaks, and preserve user privacy, which means an auditor can only inspect proofs the provider supplies. The audit therefore reduces to a consistency check on the provider's own reports. We call this a trust paradox: every audit must trust some artifact, but current frameworks trust exactly the ones a provider has the strongest reason to manipulate. We study three recent token auditing frameworks and show that a provider with ordinary commercial capabilities can systematically inflate billed token counts. In the most permissive setting, hidden reasoning usage can be inflated by 1,469% on average without detection. At current frontier reasoning prices, that turns a \$100 honest bill into roughly a \$1,569 bill on the same query. Even when the user can see the full reasoning string, tokenization ambiguity alone still allows 50.85% over-reporting below the detection threshold. These results suggest the problem is not in any specific auditor but in any audit whose evidence comes from the audited party. Restoring honest billing will require verification that ties reported token counts to evidence the provider does not control, such as trusted execution attestation, cryptographic proofs of inference, or third-party re-execution.
