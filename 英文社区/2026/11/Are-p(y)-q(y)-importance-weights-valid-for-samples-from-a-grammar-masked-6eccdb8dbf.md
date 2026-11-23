---
title: "Are p(y)/q(y) importance weights valid for samples from a grammar-masked LLM?"
source: "AI Stack Exchange"
category: "英文社区"
score: 64
published: "2026-11-23T10:53:11+08:00"
link: "https://ai.stackexchange.com/questions/50873/are-py-qy-importance-weights-valid-for-samples-from-a-grammar-masked-llm"
tags: ["重要性采样", "语法掩码解码"]
---

# Are p(y)/q(y) importance weights valid for samples from a grammar-masked LLM?

提问者讨论语法掩码LLM采样下p/q自归一化重要性权重估计是否一致，尚未开展实验。

[阅读原文](https://ai.stackexchange.com/questions/50873/are-py-qy-importance-weights-valid-for-samples-from-a-grammar-masked-llm)

## 内容

I am planning an LLM proposal layer for a finite-candidate/checker research prototype. I want to estimate a bounded checker-derived statistic under the **original model conditioned on grammatical validity**, rather than under the decoder's sampling distribution. This is a proposed integration method; no experiment has been run.

Let `p` be an autoregressive language model with a fixed prompt and tokenizer, temperature 1, and no top-k, top-p, repetition penalty, or length normalization. Let `G` be a finite language of complete token sequences, including EOS, with `p(G) > 0`. The length bound is part of `G`, rather than a separate truncation or rejection rule.

A grammar decoder samples each next token using

$$q\_t(v\mid y\_{<t}) = \frac{p\_t(v\mid y\_{<t})\,\mathbf{1}[v\in A(y\_{<t})]}{Z\_t(y\_{<t})},$$

where `A` is the set of next tokens that admit a completion in `G`, and `Z_t` is the original probability mass of that allowed set. Assume every sample terminates with EOS and every p-positive sequence in `G` remains reachable.

For independent samples `y_1, ..., y_N` drawn with replacement from `q`, I propose

$$\widehat\mu = \frac{\sum\_i w\_i f(y\_i)}{\sum\_i w\_i}, \qquad w\_i = \frac{p(y\_i)}{q(y\_i)} = \prod\_t Z\_t(y\_{i,<t}),$$

to estimate $\mathbb{E}\_{p(\cdot\mid G)}[f(Y)]$. Both sequence probabilities include EOS, and duplicate samples retain their multiplicity.

I understand from Park et al., [Grammar-Aligned Decoding, Section 2](https://arxiv.org/html/2405.21047v4#S2), that locally masked decoding generally differs from the model distribution conditioned on the grammar. My uncertainty concerns offline estimation, not constructing an exact conditional sampler.

**Is the proposed self-normalized importance estimator consistent under these assumptions, with grammar masking affecting its variance rather than invalidating the weights?** I would regard it as potentially biased at finite N, and would not claim that weighting repairs missing support caused by additional pruning.

*AI assistance disclosure: OpenAI Codex assisted with drafting this question and the illustrative setup.*
