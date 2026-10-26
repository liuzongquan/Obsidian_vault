---
title: "When Humans Leave Context Unsaid: Implicit Context as a Risk for Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.09551"
tags: ["隐式语境", "提示攻击", "语用风险"]
---

# When Humans Leave Context Unsaid: Implicit Context as a Risk for Large Language Models

提出利用隐含语境风险的攻击方法，引导LLM推断预设与含意以诱发社会有害内容。

[阅读原文](https://arxiv.org/abs/2608.09551)

## 内容

arXiv:2608.09551v2 Announce Type: replace
Abstract: Human language is grounded in pragmatics, necessitating implicit (extralinguistic) context to interpret language, e.g., world knowledge and social norms. However, such context is often implicit rather than explicitly expressed in language, requiring humans to infer the underlying contextual information necessary for language understanding. Because of its implicit nature and absence from textual corpora, it is often overlooked in the subsequent alignment process. In this paper, we demonstrate that the absence of such implicit context in training data is a risk for LLMs, and we refer to this risk as the implicit risk for LLMs. To exploit this implicit risk, we propose a method that guides LLMs to infer implicit contextual cues, such as presuppositions and implicatures, from prompts that imply social harm, and then leverages these inferred implicit context to elicit additional socially harmful content. Experimental results demonstrate that attacks exploiting the implicit risk we identify consistently outperform baseline methods by substantial margins across a diverse range of open- and closed-source models, underscoring the need for new defense methodologies that account for overlooked implicit context.
