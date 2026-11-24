---
title: "One more measured note for trl — a reward model given by name loads with the policy's revision"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-24T23:11:30+08:00"
link: "https://discuss.huggingface.co/t/one-more-measured-note-for-trl-a-reward-model-given-by-name-loads-with-the-policys-revision/192481"
tags: ["trl", "奖励模型", "revision错误"]
---

# One more measured note for trl — a reward model given by name loads with the policy's revision

反馈：GRPO/RLOO中按名称指定的奖励模型会继承策略的revision，跨仓库时加载失败。

[阅读原文](https://discuss.huggingface.co/t/one-more-measured-note-for-trl-a-reward-model-given-by-name-loads-with-the-policys-revision/192481)

## 内容

Hello everyone,

One more measured note for trl, confirmed on the shipped  
release with the cross-repo half checked directly. The row  
carries a small check anyone can run. Sharing it with  
thanks to the reporter of the issue.

**A reward model given by name loads with the policy’s revision (#8532)**

In the GRPO and RLOO trainers, a reward model given by name  
is loaded with the policy’s model\_init\_kwargs unchanged,  
revision included, and that revision is recorded as the  
reward model’s own. The report’s policy commit resolves in  
the policy repo and returns RevisionNotFoundError in the  
reward repo, so a name-given reward model cannot load  
whenever the policy is pinned to a commit — and with a tag  
or branch name the two repos share, it would silently load  
that repo’s unrelated revision instead. Dropping the  
repo-scoped keys for a reward model that names a different  
repo matches how the teacher tokenizer is already handled  
in GOLD.

The row, with its check and full numbers, lives on the  
Corrections Desk — 130 rows across eleven libraries, and  
still growing:

[huggingface.co](https://huggingface.co/datasets/nootxlm/corrections-desk)

![](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/4/e/4eb5f8ea7bcbc8eee18be031a6775494f3f0f55a_2_690x372.png)

### [nootxlm/corrections-desk · Datasets at Hugging Face](https://huggingface.co/datasets/nootxlm/corrections-desk)

Dataset. Explore, preview and download it on Hugging Face.

If a measurement disagrees with what you see, the check is  
the fastest way to show it — each one prints its numbers  
either way.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/one-more-measured-note-for-trl-a-reward-model-given-by-name-loads-with-the-policys-revision/192481)
