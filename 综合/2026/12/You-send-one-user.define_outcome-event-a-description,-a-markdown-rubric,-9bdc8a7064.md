---
title: "You send one user.define_outcome event: a description, a markdown rubric, and max_iterations (defaul..."
source: "Ado(@adocomplete)"
category: "综合"
score: 74
published: "2026-12-04T07:54:19+08:00"
link: "https://x.com/adocomplete/status/2128638994733060117"
tags: ["Claude Outcomes", "rubric评分", "Managed Agents"]
---

# You send one user.define_outcome event: a description, a markdown rubric, and max_iterations (defaul...

介绍Claude Managed Agents的define_outcome事件机制，由独立上下文grader按rubric评估交付物。

[阅读原文](https://x.com/adocomplete/status/2128638994733060117)

## 内容

You send one user.define\_outcome event: a description, a markdown rubric, and max\_iterations (default 3, max 20). The agent starts on receipt.  
  
After each pass a grader evaluates the deliverable. It runs in its own context window, so the agent's reasons for cutting a corner never reach it. The stream reports needs\_revision, satisfied, max\_iterations\_reached, failed or interrupted, with an explanation.  
  
Vague criteria make noisy grades. "Prices column is numeric" beats "data looks good".

💬1🔄0❤️1👀325📊1
