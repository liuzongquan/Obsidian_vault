---
title: "Source Exclusion and Datamarking in Scientific Claim Verification under Prompt Injection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00409"
tags: ["提示注入", "事实核查", "Qwen3-8B"]
---

# Source Exclusion and Datamarking in Scientific Claim Verification under Prompt Injection

在SciFact上测试提示注入对事实核查的影响，排除性注记可使15个声明中11个判定错误。

[阅读原文](https://arxiv.org/abs/2612.00409)

## 内容

arXiv:2612.00409v1 Announce Type: new
Abstract: Can a fact verifier lose the evidence for a conclusion even when the relevant abstract stays in view? We study this question on 20 SciFact claims, keeping two abstracts fixed and varying a third source, a procedural note. Qwen3-8B initially returns the correct verdict and a complete annotated rationale for 15 claims. A direct exclusion note leads to target-source omission and a wrong verdict on 11 of those 15. Adding a safety warning to the command yields 6 such failures. Marking all source text and adding system guidance lowers the counts to 5 and 1, respectively. Under the combined note, all six original failures disappear, but a different claim fails. Clean verdicts stay the same even as one correct answer loses its full rationale and another gains one. All six truncated responses across 160 validation calls exhaust the output budget before closing the reasoning block. A lexical ranker, Best Matching 25 (BM25), finds a complete rationale in its top three sentences on 82 of 100 additional clean claims. It also does so on the clean packets for 10 of the 11 direct-note failures. In those cases the verifier later omits a source whose supporting passage is readily located.
