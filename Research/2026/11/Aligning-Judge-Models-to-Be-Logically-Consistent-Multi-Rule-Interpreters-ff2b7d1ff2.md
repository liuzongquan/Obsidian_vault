---
title: "Aligning Judge Models to Be Logically Consistent Multi-Rule Interpreters"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29975"
tags: ["多规则不一致", "Judge模型", "GRPO"]
---

# Aligning Judge Models to Be Logically Consistent Multi-Rule Interpreters

揭示judge模型在完整规则集下判断更宽松的多规则不一致问题，比较提示、GRPO训练和规则精炼。

[阅读原文](https://arxiv.org/abs/2611.29975)

## 内容

arXiv:2611.29975v1 Announce Type: new
Abstract: Technical governance of AI models will soon require them to reason over and follow thousands of rules from different jurisdictions. However, as we show in this work, presenting an entire ruleset to a judge model---rather than asking it to judge one rule at a time---changes the way the model interprets the requirements, making it reach conclusions that conflict with its rule-by-rule judgments. We call this challenge multi-rule inconsistency and find that models are more lenient when judging rules embedded within the full ruleset than when judging rules separately. For example, we find that when a safety-critical rule prohibiting a model from pursuing objectives other than those it was given appears in a larger ruleset, all tested judge models are less likely to deem it violated. We examine several methods for reducing inconsistency, including prompting, consistency training using GRPO, and iterative rule refinement. As in human statutory interpretation, surrounding rules shape how a rule is interpreted. Unlike the legal setting, however, these interactions are currently happening implicitly inside the judge model's reasoning. We argue that multi-rule interactions must be measured and handled explicitly by ruleset designers to prevent undetected shifts in interpretation from causing downstream alignment failures.
