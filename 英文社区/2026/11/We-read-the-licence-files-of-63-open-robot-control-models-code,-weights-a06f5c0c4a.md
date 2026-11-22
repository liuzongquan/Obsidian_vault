---
title: "We read the licence files of 63 open robot-control models: code, weights and training data separately"
source: "Hugging Face Forums"
category: "英文社区"
score: 77
published: "2026-11-22T08:15:37+08:00"
link: "https://discuss.huggingface.co/t/we-read-the-licence-files-of-63-open-robot-control-models-code-weights-and-training-data-separately/192343"
tags: ["机器人模型", "许可证", "GR00T N1.5"]
---

# We read the licence files of 63 open robot-control models: code, weights and training data separately

作者梳理 63 个开源机器人控制模型的代码、权重与训练数据许可，仅 5 个三部分均允许商用，并记录许可条款变动。

[阅读原文](https://discuss.huggingface.co/t/we-read-the-licence-files-of-63-open-robot-control-models-code-weights-and-training-data-separately/192343)

## 内容

A question that comes up when a robot demo starts turning into a product: may we use this model commercially? The answer is rarely one licence. A model’s code, its checkpoints and its training data usually carry separate terms, and they often disagree.

We went through 63 robot-control models from 36 organisations (55 for manipulation, the rest locomotion, navigation and self-driving) and recorded, for each part, what its licence states about commercial use: permitted, not permitted or unclear. The rule: the licence file decides; where a repository has no licence file, its licence field does; README and model-card prose do not count.

What the table shows on 21 November 2026:

* **Code** is the easy part: 59 of 63 permit commercial use. The other 4 have no licence file in the code repository.
* **Weights**: 38 permitted, 9 not permitted, 16 unclear. All 16 unclear ones are checkpoints with no licence file and no licence field.
* **Code and weights disagree in 9 models**: an open-source licence on the code and a non-commercial licence on the checkpoints. GR00T N1.5 and N1.6 are two of them (Apache-2.0 code, NVIDIA’s non-commercial licence on the weights).
* **Training data** is where most models stop: 56 of 63 are unclear. Typical reasons: the data is not released, the card does not name it, or it is a mixture such as Open X-Embodiment with no licence file of its own.
* **All three parts permitted: 5 of 63.** MolmoAct2, MolmoAct2-BimanualYAM, GraspMolmo, and LeRobot’s ACT (ALOHA simulated cube transfer) and Diffusion Policy (PushT) checkpoints.

Terms also move, so we keep daily copies of each repository’s licence file, licence field, gating and model card, and compare them. The clearest case so far: on 10 November 2026 NVIDIA replaced the non-commercial LICENSE in `nvidia/GR00T-N1.7-3B` with the NVIDIA Open Model License. N1.7’s weights went from not permitted to permitted; N1.5 and N1.6 stayed as they were.

The table, with the source of each term and a page per model: [Robot Model Licences: Declared Terms and Changes | WattSaid™](https://starfindai.com/wattsaid/physical-ai)

Limits: it records what each source declares, as of the review date on each model; it is not legal advice. “Unclear” means we could not establish the terms from the files, not that use is forbidden. Data terms follow the main datasets a card names; we do not check large collections component by component.

If you maintain one of these models and a row is wrong or out of date, reply here and we will correct it with a dated note. Suggestions for models to add are welcome.

Disclosure: I work at Starfind AI, which maintains the table. It is free to read; we also sell model selection reports built on it.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/we-read-the-licence-files-of-63-open-robot-control-models-code-weights-and-training-data-separately/192343)
