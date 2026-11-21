---
title: "2M reasoning examples for fine-tuning small models, with worked solutions and a Python answer checker"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-21T22:23:48+08:00"
link: "https://discuss.huggingface.co/t/2m-reasoning-examples-for-fine-tuning-small-models-with-worked-solutions-and-a-python-answer-checker/192328"
tags: ["CAEL数据集", "推理微调", "小模型"]
---

# 2M reasoning examples for fine-tuning small models, with worked solutions and a Python answer checker

发布 CAEL Verified Reasoning 数据集，含 200 万条合成推理样例、生成器与 Python 答案校验器。

[阅读原文](https://discuss.huggingface.co/t/2m-reasoning-examples-for-fine-tuning-small-models-with-worked-solutions-and-a-python-answer-checker/192328)

## 内容

I built CAEL Verified Reasoning for people training small language models. It has 2 million synthetic examples across eight areas, including arithmetic, logic, multi-turn memory, conflicting reports, and grid puzzles. The rule-based solvers behind CAEL generate each problem, calculate its reference answer, and write out the solution. The dataset is licensed under CC BY 4.0.

One question I wanted to explore was whether a model can tell when it has enough information to answer. Say I tell you my second bike ride took four minutes less than my first and ask how long the first ride took. You’d have to ask me for another detail. If I add that the second ride took 18 minutes, you can work out the answer. Around 37,000 examples deal with missing information, contradictory premises, or facts the user never supplied.

There are 1.98 million training examples, 20,000 test examples, and a separate hard split of 1,427. I’ve included the generator and a Python answer checker so you can make fresh examples and score model replies. The hard split uses the same generator, which leaves an open question I’d like to test: does fine-tuning still help when someone else writes the questions?

You can inspect a training example without downloading the whole dataset:  
from datasets import load\_dataset

```
from datasets import load_dataset

rows = load_dataset("vynly/cael-verified-reasoning", split="train", streaming=True)
row = next(iter(rows))
print(row["messages"], row["answer"], row["solution"], sep="\n\n")
```

[CAEL Verified Reasoning on Hugging Face](https://huggingface.co/datasets/vynly/cael-verified-reasoning)

If you try it with a small model, I’d love to know which one you used and see one question where a change in wording made it go from right to wrong. Those examples would help me decide what to add next.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/2m-reasoning-examples-for-fine-tuning-small-models-with-worked-solutions-and-a-python-answer-checker/192328)
