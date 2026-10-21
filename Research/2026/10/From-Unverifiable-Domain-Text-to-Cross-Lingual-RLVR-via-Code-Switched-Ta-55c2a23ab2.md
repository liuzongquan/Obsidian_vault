---
title: "From Unverifiable Domain Text to Cross-Lingual RLVR via Code-Switched Task Synthesis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25399"
tags: ["代码切换", "跨语言RLVR", "韩语医疗"]
---

# From Unverifiable Domain Text to Cross-Lingual RLVR via Code-Switched Task Synthesis

提出代码切换任务合成，从不可验证英语领域文本构建跨语言RLVR任务，在韩语医疗等基准优于单语基线。

[阅读原文](https://arxiv.org/abs/2610.25399)

## 内容

arXiv:2610.25399v1 Announce Type: new
Abstract: Reinforcement Learning with Verifiable Rewards (RLVR) can improve reasoning in large language models, but specialized non-English domains expose a data mismatch. Raw English domain text is often available, while target-language RLVR tasks with verifiable rewards are scarce. We introduce code-switched task synthesis for cross-lingual RLVR, a data-centric approach that derives target-language and code-switched RLVR task variants from otherwise unverifiable English domain text. Using fill-in-the-middle multiple-choice QA as a seed task format, we synthesize automatically verifiable tasks from domain passages and reshape them into cross-lingual variants. These variants preserve the same evidence-answer relation but change how English and target-language evidence are presented during RLVR. On Korean medical benchmarks and cybersecurity benchmarks across four target languages, code-switched training outperforms matched monolingual and bilingual-mixture baselines on average target-language performance while maintaining comparable English performance. Additional analyses provide evidence of better target-language input understanding and stronger cross-lingual alignment in both model outputs and internal representations. These results suggest that code-switched training helps target-language inputs access domain reasoning learned more strongly in English.
