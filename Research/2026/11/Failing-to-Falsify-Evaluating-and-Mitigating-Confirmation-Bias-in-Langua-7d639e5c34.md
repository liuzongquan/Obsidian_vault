---
title: "Failing to Falsify: Evaluating and Mitigating Confirmation Bias in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.02485"
tags: ["确认偏误", "规则发现", "LLM干预"]
---

# Failing to Falsify: Evaluating and Mitigating Confirmation Bias in Language Models

在11个LLM上发现确认偏误，反例提示干预将规则发现率从42%提至56%，并可用蒸馏缓解。

[阅读原文](https://arxiv.org/abs/2604.02485)

## 内容

arXiv:2604.02485v2 Announce Type: replace
Abstract: Confirmation bias, the tendency to seek evidence that supports rather than challenges one's belief, hinders one's reasoning ability. We examine whether large language models (LLMs) exhibit confirmation bias by adapting the rule-discovery study from human psychology: given a sequence of three numbers (a "triple"), an agent engages in an interactive feedback loop where it (1) proposes a new triple, (2) receives feedback on whether it satisfies the hidden rule, and (3) guesses the rule. Across eleven LLMs of multiple families and scales, we find that LLMs exhibit confirmation bias, often proposing triples to confirm their hypothesis rather than trying to falsify it. This leads to a slower and less frequent discovery of the hidden rule. We further explore intervention strategies developed for humans (e.g., encouraging the agent to consider counterexamples). We find that prompting LLMs with such instructions consistently decreases confirmation bias in LLMs, improving rule discovery rates from 42% to 56% on average. Lastly, we mitigate confirmation bias by distilling intervention-induced behavior into LLMs, showing generalization to a new domain (the Blicket test) and beyond rule discovery (mathematical self-correction). Our work shows that confirmation bias is a limitation of LLMs in hypothesis exploration, and that it can be mitigated via injecting interventions designed for humans.
