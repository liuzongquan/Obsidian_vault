---
title: "My First 1B transformer model trained from scratch has published"
source: "Hugging Face Forums"
category: "英文社区"
score: 62
published: "2026-10-29T21:39:38+08:00"
link: "https://discuss.huggingface.co/t/my-first-1b-transformer-model-trained-from-scratch-has-published/191209"
tags: ["1B模型", "从零训练", "FP8"]
---

# My First 1B transformer model trained from scratch has published

一名八年级学生在单张RTX 5080上从零训练1B参数模型，分享FP8精度与自写数据预取等提速经验。

[阅读原文](https://discuss.huggingface.co/t/my-first-1b-transformer-model-trained-from-scratch-has-published/191209)

## 内容

Hello everyone, my nickname is Digilidaahz, also a grade 8 student. Starting from the month August, I have the idea of training a 1B model from scratch, where it can actually chat to me, so I quickly started the project with my interest in this field.

My hardwares were:  
single RTX 5080 and 64gb ddr5

So at the start of the training, I downloaded some fineweb-edu, finemaths 4+, cosmopedia, and tinybrain pretrain corpus, and just merge them together and started running in Win11, for pretrain. But I found that the speed of 6400 toks/s is too slow, with the recommendation on hf, I change the enviroment into wsl2 Ubuntu-24.04, where the speed actaully rises to 8000-9000 toks/s in average.

I kept reading some articles on github and suddenly found that decreasing the precision and a AdamW 8-bit optimizer will decrease the vram usage and improve the training speed. So I imported the torchau library and starting training with FP8 precision; this let me close gradient-checkpoint, meaning now enabling torch.compile will not cause graph break, so after all this, my final speed became in between 19000 toks/s and 21000 toks/s , sometimes I found that the toks/s suddenly drop to 10000 toks/s because of I/O issues, I hand wrote my data prefetcher that actaully fix a bit of that ![:slight_smile:](https://emoji.discourse-cdn.com/apple/slight_smile.png?v=15 ":slight_smile:") .

Later, I tried to train the model using FP4 precision, but faced problems such as missing PTX .rs instructions, so it is either missing I think or unsupported in the current Triton compiler stack for the sm\_120. I actually tried to use the nvfp4-sm120 this community version on github, but the results shows that the 21000 toks/s drops to 1700 toks/s in average.

I kept training until the pretrian .pt checkpoint reaches the CHinchilla optimal, of 1B params : 20B tokens, I firstly uses the deepseek api to generate sft data, but resulting in disaster, I quickly changed to the smol smol talk dataset on hf. Where after finetuning, the final loss is around 1.2-1.35, and the validation run shows a loss of 1.32.

The model is now available on hf, I have published currently 3 versions where 2 versions is the pretrained base model, one is the early stage 7 tokens version, and the other is the one reaching the Chinchilla optimal, the other version which is named Freedream-1B-Instruct-V1-Experimental, this finetuned model now has the ability to chat with people, I think the performance will be considered bad compaered to many other projects in hf, it hallucinations in maths, code, and facts, so don’t hve a high expectation on this one. Now, I am training the v1.1 finetune version, also will publish the 50B tokens overtrain version in future of the base model.

This is the url to see my model:

* [Digilidaahz/Freedream-1B-Instruct-V1 · Hugging Face](https://huggingface.co/Digilidaahz/Freedream-1B-Instruct-V1) , Digilidaahz/Freedream-1B-Instruct-V1
* [Digilidaahz/Freedream\_1B\_BaseModel · Hugging Face](https://huggingface.co/Digilidaahz/Freedream_1B_BaseModel) , Digilidaahz/Freedream\_1B\_BaseMode (I forgot to publish the tokenizer file in it, you can find it in the instruct version, but I still need to finish the use.py that can let people finetune it )

Thank you for reading, have a good day ![:slight_smile:](https://emoji.discourse-cdn.com/apple/slight_smile.png?v=15 ":slight_smile:")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/my-first-1b-transformer-model-trained-from-scratch-has-published/191209)
