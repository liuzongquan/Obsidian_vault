---
title: "Confidence scores often separate but do not reliably block prompt-injection hijacks of text classifiers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02522"
tags: ["提示注入", "置信度阈值", "分类器劫持"]
---

# Confidence scores often separate but do not reliably block prompt-injection hijacks of text classifiers

测试低置信度报警防提示注入，5%误报率下仍漏掉36-73%劫持；攻击者称标签确定可使漏检升至95-100%。

[阅读原文](https://arxiv.org/abs/2611.02522)

## 内容

arXiv:2611.02522v2 Announce Type: replace
Abstract: Many programs ask a language model to sort text into categories and act on the label. Text an attacker plants can change that label, a hijack. A common safeguard raises an alarm when confidence is low. We tested it on three large language models (LLMs) and two decision models that do not write text. On news it looked promising: hijacked answers were usually less confident than normal ones (AUROC 0.92-0.93). But set for a 5% false alarm target, it missed 36-73% of a plain injected note's hijacks on the LLMs. One added sentence, calling the attacker's label certain, raised this to 95-100% (98-100% on movie reviews) and needs no queries to use. On the LLMs, a second LLM, a reworded question and a brief warning did not stop it. Rules marking the input as data did, if sent as a system message: its hijacks fell to 1-3% on the LLMs; the same rules placed after the question left 33% on one. The decision models were hijacked less often by these notes and the warning protected one, but on news most of the sentence's hijacks passed. Confidence safeguards should be tested at their working alarm rate against attacks that claim certainty.
