---
title: "Accept Changes, Reject Attacks: Robust Memory Management for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41056"
tags: ["记忆投毒", "过期记忆", "证据条件准确率"]
---

# Accept Changes, Reject Attacks: Robust Memory Management for LLM Agents

把LLM Agent记忆鲁棒性形式化为同时处理过期与投毒，提出证据条件准确率指标与一次性微调方案，总体ECA提升一倍以上。

[阅读原文](https://arxiv.org/abs/2610.41056)

## 内容

arXiv:2610.41056v1 Announce Type: cross
Abstract: Since large language model (LLM) agents rely on long-term memory, what they store now shapes what they do later. A memory manager decides how each input changes this memory and which records the agent acts on. It can fail in two ways: keeping a fact that has since changed (outdated memory), or storing a planted passage or injected instruction (memory poisoning). Most prior work studies them separately, yet they call for opposite write decisions, so no fixed write rule handles both. We therefore formalize memory robustness as handling both without doing worse on other inputs. Since accuracy checks only the answer, we measure robustness with evidence-conditioned accuracy (ECA), which also checks that the records the manager selects include all the evidence the answer needs, updated and free of attacks. However, existing memory systems and defenses are not more robust than an untuned manager on our test sets. We improve robustness with a simple one-shot recipe that fine-tunes the manager on episodes synthesized around a single conversation with inserted changes and attacks. On three backbones, it improves every category score on our test sets and more than doubles the untuned manager's overall ECA, though robustness remains incomplete.
