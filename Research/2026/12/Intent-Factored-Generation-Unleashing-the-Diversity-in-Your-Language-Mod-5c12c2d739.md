---
title: "Intent Factored Generation: Unleashing the Diversity in Your Language Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.09659"
tags: ["IFG", "意图分解", "采样多样性"]
---

# Intent Factored Generation: Unleashing the Diversity in Your Language Model

提出意图因子化生成IFG，先采样语义密集意图再生成回复，提升推理与代码任务的探索与多样性。

[阅读原文](https://arxiv.org/abs/2506.09659)

## 内容

arXiv:2506.09659v2 Announce Type: replace
Abstract: Obtaining meaningfully diverse high-quality samples from Large Language Models (LLMs) for a fixed prompt remains an open challenge. Current methods often only operate at the token-level, paraphrasing the same response. This is problematic because it leads to poor exploration on reasoning problems and to unengaging, repetitive conversational agents. To address this, we propose \*\*I\*\*ntent \*\*F\*\*actored \*\*G\*\*eneration (\*\*IFG\*\*), factorising the sampling process into two stages. First, we sample a \*semantically dense\* intent that anchors the sample, e.g., a summary or keywords. Second, we sample the final response conditioning on both the original prompt and the intent from the first stage. This \*factorisation\* allows the use of a higher temperature during the intent step to promote conceptual diversity, and a lower temperature during the final generation to ensure the outputs are coherent. We find that prompting the model to explicitly state its intent for each step of the chain-of-thought before generating the step is beneficial for reasoning tasks. We show that our simple method is highly effective across a diverse set of tasks. We find that this method improves both exploration and final performance on math and code tasks, and combines well with Reinforcement Learning from Verifier Feedback (RLVF). We also show that our method can be used to increase the diversity of instruction-tuned models. Finally, we demonstrate that our method leads to higher quality diverse samples on a language modelling task, on a new dataset that we open-source. IFG is easy to implement and can be used with off-the-shelf LLMs to improve the performance-diversity tradeoff. Full implementation at github.com/FLAIROx/IFG.
