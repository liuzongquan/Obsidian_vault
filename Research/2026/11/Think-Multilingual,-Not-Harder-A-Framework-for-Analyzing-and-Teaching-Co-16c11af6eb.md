---
title: "Think Multilingual, Not Harder: A Framework for Analyzing and Teaching Code-Switched Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.15490"
tags: ["代码切换", "多语言推理", "CoRe"]
---

# Think Multilingual, Not Harder: A Framework for Analyzing and Teaching Code-Switched Reasoning

构建CoRe与EnCoRe语料研究LLM代码切换推理，发现语义准确的混合语种与均衡配比有益。

[阅读原文](https://arxiv.org/abs/2604.15490)

## 内容

arXiv:2604.15490v5 Announce Type: replace
Abstract: Recent developments in reasoning capabilities have enabled large language models (LLMs) to solve increasingly complex tasks. Interestingly, while reasoning models are often trained to generate monolingual text, LLMs have also been observed to code-switch (i.e., mix languages). Prior works have either viewed code-switching as an undesirable error, attempted to control code-switching through modifications to input prompts or the output decoding process, or focus on narrow subsets of languages, domains, tasks, and models. We address these gaps by introducing the first linguistically and behaviorally motivated fine-tuning framework for identifying beneficial code-switched reasoning behaviors in LLMs and teaching these models to code-switch more effectively for reasoning. First, we create the Code-Switched Reasoning (CoRe) corpus, consisting of 14k reasoning traces from 17 models, 23 languages, 12 scripts, and diverse reasoning domains, providing insights into potentially helpful code-switching behaviors. Then, we expand CoRe into the Extended Code-Switched Reasoning corpus (EnCoRe) with 40 carefully curated datasets for training and evaluating six interventions on code-switching in reasoning across three models and seven languages, totaling 120 fine-tuning conditions. Across 80k+ reasoning traces from both language/culture-agnostic and -specific evaluations, English-dominated reasoning, semantically accurate code-switching, and a more even mix of languages are positively associated with correct answers, whereas dense switching is associated with incorrect answers. Moreover, we are able to elicit positive behaviors through fine-tuning tasks that do not directly demonstrate code-switching. Our work suggests that small but well-curated datasets can change how reasoning models code-switch, allowing us to reap the benefits of reasoning in the many languages that lack large-scale reasoning data.
