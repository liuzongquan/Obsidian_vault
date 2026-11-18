---
title: "Master-Thesis: Syntax Probing of Instruction Models"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-11-18T19:36:08+08:00"
link: "https://discuss.huggingface.co/t/master-thesis-syntax-probing-of-instruction-models/192040"
tags: ["句法探针", "指令模型", "主谓一致"]
---

# Master-Thesis: Syntax Probing of Instruction Models

硕士论文系统评测不同数据集与架构下指令模型的语法能力，发现其对无意义但合语法句子掌握较差，语法纠错训练对句法泛化提升最大。

[阅读原文](https://discuss.huggingface.co/t/master-thesis-syntax-probing-of-instruction-models/192040)

## 内容

[Download of the full study as PDF-Version](https://gitlab.com/Bachstelze/syntax_llama/-/blob/main/Abgabe-Syntax_probing_of_instruction_models.pdf)

Abstract:

The upgrowth of larger models of language is proceeding rapidly. So that, they already impact our natural language development. Nevertheless, neither the basic linguistic structures are evaluated in new models, nor do we have a theoretical concept of how this development is changing our language. This study aims to explore fundamental linguistic abilities by systematically evaluating the impact of different datasets and language model architectures. Surprisingly, the tested instruction models are not very good at applying general grammar rules, especially for nonsensical but well-formed sentences. This observation is supported by a comparison between decoder-only models and ensemble encoder-decoder models constrained to a single GPU setup. In particular, subject-verb agreement is evaluated with recent instruction models. Following instructions is a task that mitigates overfitting but does not automatically generalise, even when the dataset is long or deduplicated. Linguistic training sets can help to generalise. Grammar error correction has the greatest impact on syntactic generalisation. Universal dependency generation, paraphrase identification, Fill-in-the-Middle, and in-context learning also have a positive effect. All these instruction sets have the incentive to recognise the reflexive instruction verb. Bi-directional encoders such as roBERTa have the highest level of linguistic knowledge, which is comparable to that of a human being. So encoders can well contextualise textual representations or other modalities. Even though, the use of these checkpoints for generic instruction following does not make use of their syntactic knowledge. This demonstrates the phenomenon of hidden language knowledge. In contrast, models that are pre-trained generatively can apply the linguistic knowledge directly to the downstream task. However, decoder-only models are generally limited in their unidirectional dependencies. As a result, decoder-only models have lower language abilities than humans. Better architectures and the choice of pre-training data can improve this. Yet, there is a large regression from the first generative pre-trained transformer (GPT-1) which is still the best generative model in this setting.

Datasets:  
 [Bachstelze/GEC\_CoT\_explanation](https://huggingface.co/datasets/Bachstelze/GEC_CoT_explanation)  
 [Bachstelze/PAWS\_CoT\_explanation](https://huggingface.co/datasets/Bachstelze/PAWS_CoT_explanation)

Future research:  
One might think about training the recent deepseek architecture as causal encoder-decoder and mitigate the wrong training objective of t5-models and re-add the bi-directional potential to generative models.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/master-thesis-syntax-probing-of-instruction-models/192040)
