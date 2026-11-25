---
title: "Evolutionary AI Control: Population-Level Safety Under Reproduction, Heredity, and Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31312"
tags: ["进化式AI控制", "种群安全", "复制遗传"]
---

# Evolutionary AI Control: Population-Level Safety Under Reproduction, Heredity, and Selection

证明开放多智能体系统中繁殖、继承与选择下安全证书的成立条件，并用四个反例展示授权副本、谱系互促与规则交替导致的失控增长。

[阅读原文](https://arxiv.org/abs/2611.31312)

## 内容

arXiv:2611.31312v1 Announce Type: cross
Abstract: An AI agent can satisfy every individual safety check and still give rise to a population that violates a collective safety limit. This risk arises in open multi-agent systems, where agents copy themselves, modify their successors, and change system membership during a run. Selection then shifts the population toward traits outside the developers' optimization targets. We prove conditions under which safety guarantees persist through reproduction, inheritance, and selection, and we characterize how they fail.
Four counterexamples illustrate these failures. Unauthorized copies, which violate a specified reproductive restriction, can each leave fewer than one successor on average while their expected number grows without bound under continued production from an expanding authorized population. Two lineages can each decline in isolation yet grow exponentially when they interact. Alternating between reproductive rules can drive growth even when each rule, applied alone, suppresses it. Selection can raise the population's average rate of unauthorized reproduction above a certified limit even though every agent's rate remains fixed.
Whereas existing verification methods assume fixed or registered membership, we prove safety certificates, under stated assumptions, for populations whose agents create successors during a run. The main result bounds the expected cumulative harm over a run, including when a scheduler adapts the reproductive rules to the observed history. Further conditions cover every population state reachable through evolution and preserve reproductive restrictions as descendants inherit modifications. Drawing on the mechanisms by which multicellular organisms control cell reproduction, the framework enables developers to specify and verify these controls before deployment.
