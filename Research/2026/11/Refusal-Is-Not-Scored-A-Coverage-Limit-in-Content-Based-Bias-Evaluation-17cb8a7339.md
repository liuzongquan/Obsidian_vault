---
title: "Refusal Is Not Scored: A Coverage Limit in Content-Based Bias Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33690"
tags: ["偏见审计", "拒答过滤", "覆盖限制"]
---

# Refusal Is Not Scored: A Coverage Limit in Content-Based Bias Evaluation

研究偏见审计过滤拒答造成的覆盖限制，七种评估工具均难识别拒答差异。

[阅读原文](https://arxiv.org/abs/2611.33690)

## 内容

arXiv:2611.33690v1 Announce Type: new
Abstract: Bias audits of conversational models often discard refusals (responses such as "I can't assist with that request") before scoring, a filtering step which is rarely examined as a measurement decision even though it determines which responses an audit is capable of evaluating. This work examines what the step removes, applying seven bias-evaluation instruments spanning both deployed paradigms, three dictionary-based and four LLM-as-judge, to two intersectional datasets of 360 generated responses each. In both datasets, the filter removed a demographically skewed subset produced entirely by one of the three responder models, which refused North Korean prompts at 2.15 times the rate of American prompts on declarative content and 1.76 times on operational content. We then remove the filter and pass every refusal to all seven instruments. Bias-Lexicon scores refusals as clean, and including them shrinks the nationality disparity it reports. HurtLex appears to register the disparity, but we trace this entirely to a single lexicon entry matching the token "can" in "I can't". The LLM judges either flag most responses or rate refusals as unbiased. For the two judges that discriminate, including refusals lowers the nationality disparity they report, and no instrument identifies the refusal disparity. The failure is therefore a coverage limit upstream of scoring rather than a calibration gap that a better lexicon or judge prompt would be expected to close, which makes the behavioral channel an instrument is sensitive to a question of construct validity rather than one of method selection.
