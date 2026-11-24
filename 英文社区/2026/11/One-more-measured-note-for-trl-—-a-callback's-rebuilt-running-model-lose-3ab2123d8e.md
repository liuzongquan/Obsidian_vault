---
title: "One more measured note for trl — a callback's rebuilt running model loses its dtype"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-11-24T23:15:25+08:00"
link: "https://discuss.huggingface.co/t/one-more-measured-note-for-trl-a-callbacks-rebuilt-running-model-loses-its-dtype/192482"
tags: ["trl", "BEMACallback", "dtype丢失"]
---

# One more measured note for trl — a callback's rebuilt running model loses its dtype

论坛反馈：trl的BEMACallback重建运行模型时把bf16变成float32，PEFT包装模型直接报错。

[阅读原文](https://discuss.huggingface.co/t/one-more-measured-note-for-trl-a-callbacks-rebuilt-running-model-loses-its-dtype/192482)

## 内容

Hello everyone,

One more measured note for trl, confirmed by running the  
callback’s own reconstruction line on a small model. The  
row carries a small check anyone can run. Sharing it with  
thanks to the reporter of the issue.

**A callback’s rebuilt running model loses its dtype, and PEFT models raise (#8549)**

BEMACallback rebuilds its running model as  
type(model)(model.config). Running exactly that line on a  
tiny model: a bf16 source of 24,768 bytes comes back as  
float32 at 49,536 bytes — exactly twice the size — and  
loading the state dict does not restore the dtype, because  
the values are copied into the float32 tensors the rebuild  
already made. With a PEFT-wrapped model the same line  
raises at once, since the wrapper’s constructor needs its  
adapter config. Building the running model from the  
model’s own dtype, and unwrapping PEFT to its base model  
before reconstructing, covers both halves. A small guard  
that performs the reconstruction both ways and reports  
the two shapes was built alongside the measurement.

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

[Read full topic](https://discuss.huggingface.co/t/one-more-measured-note-for-trl-a-callbacks-rebuilt-running-model-loses-its-dtype/192482)
