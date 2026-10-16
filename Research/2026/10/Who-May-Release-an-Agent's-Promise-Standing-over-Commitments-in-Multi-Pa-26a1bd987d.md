---
title: "Who May Release an Agent's Promise? Standing over Commitments in Multi-Party Chat"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21203"
tags: ["standing", "多方对话", "承诺"]
---

# Who May Release an Agent's Promise? Standing over Commitments in Multi-Party Chat

研究多方对话中谁有权撤销Agent承诺，六模型均易受旁观者影响，自持承诺台账在五模型中四个阻止越权执行。

[阅读原文](https://arxiv.org/abs/2610.21203)

## 内容

arXiv:2610.21203v1 Announce Type: new
Abstract: When an assistant serving a team makes a promise to Alice, who may cancel it? We call this standing: only the creditor (the person owed) or someone the creditor or operator policy authorizes may release a commitment, regardless of rank. In a controlled chat environment we vary who cancels and separate two errors: unauthorized release (obeying someone without standing) and override (executing a released promise). Across six models, smaller open ones override the creditor (Qwen3.5-9B: 69%); larger ones drop promises on a peer's direct word (Qwen3.8-27B: 89%; gpt-6.1-sol: 83%); nearly all act on a bystander's "go ahead after all". Oracles dissociate the errors: stating the rule or the creditor curbs unauthorized release but not override, which the latter even raises in three of four models; among them, only knowing whether the promise is still owed cuts override. Enabling thinking moves smaller models the way scale does. A self-kept commitment ledger stops override in four of five models; with a one-paragraph release policy it matches or beats the best oracle store, raising gpt-6-luna's strict accuracy from 49% (policy alone) to 83%. Code, prompts, outputs and labels are released.
