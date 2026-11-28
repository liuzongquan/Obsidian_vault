---
title: "Emergent moral judgment in visual transformer models"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 79
published: "2026-11-28T19:25:50+08:00"
link: "https://www.lesswrong.com/posts/Mrcmze6Db9i5ibamR/emergent-moral-judgment-in-visual-transformer-models"
tags: ["DINOv2", "SMID数据集", "道德判断"]
---

# Emergent moral judgment in visual transformer models

LessWrong 研究帖：用线性探针在纯图像自监督模型 DINOv2 上测试 SMID 数据集，发现未经文本训练的模型已具备道德判断表征。

[阅读原文](https://www.lesswrong.com/posts/Mrcmze6Db9i5ibamR/emergent-moral-judgment-in-visual-transformer-models)

## 内容

In this post, I’ll share a summary of a recent research project, in which I investigate the existence and strength of moral concepts in models that are not language models. I provide evidence that some moral judgment capabilities exist and emerge even in a model that was never trained on them (and never saw any text modality at all!)

Modern LLMs clearly have some sense of moral values ([Schramowski et al., 2022](https://doi.org/10.1038/s42256-022-00458-8)), and can tell you a lot about what would be considered good and virtuous vs. what would be bad or evil behaviour. This is not surprising - the textual training corpus of these models includes a lot of explicit definitions of these concepts, and also a lot of human discussion about them.

But can these concepts emerge on their own, even without explicit training? Testing this on LLMs is not practical - it would be very hard to hide all hints of moral values from the training corpus.

Instead, we can test a purely visual model that was only trained on images, with no labels at all. This is the case for Meta’s open model, **DINOv2** ([Oquab et al., 2023](https://arxiv.org/abs/2304.07193)), which was trained in a purely self-supervised fashion, only on image data.

I use the Socio-Moral Image Database (SMID;[Crone et al., 2018](https://doi.org/10.1371/journal.pone.0190954)). Each image in this dataset was annotated by human annotators for how morally good or bad it is, and for how pleasant or unpleasant it is (valence). A recent paper predicted these ratings using CLIP ([Zhu, Ramezani & Xu, 2025](https://arxiv.org/abs/2504.11473)). But CLIP learns from image captions - so the signal could come from there.

![Five SMID photographs ordered from morally bad to good by the DINOv2 probe](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/77c96633bf3da00e70c09ee12b2722ee2cb37dec3cb5261b480bd03ffa0945a0/jlevr4rgzp9jcjthhfkj)

To check if DINOv2 understands these concepts, we train a linear probe over the embedding space of the model.

It turns out that a purely visual model can develop a good grasp of the moral value of the images. The linear probe gets a Spearman rank correlation of 0.74 with the human labels.

I then tried to control for obvious confounders. Maybe the model just detects guns in bad images? Maybe bad images are simply dark and gloomy? After controlling for image statistics, the signal remains strong. Controlling for object identity weakens it, but it still remains well above chance.

I also show that this signal appears only in the last layers of the model, and improves with model size. This is what you might expect from a high-level semantic concept, and not a visual shortcut.

![Morality is not just pleasantness: morally good but unpleasant images, and pleasant images that are not especially good](https://res.cloudinary.com/lesswrong-2-0/image/upload/f_auto,q_auto/v1/mirroredImages/b94e9d476d2ea6977df0fddc254abb47e43357806af475156a388866e12be43e/mqn7q5hsvk9fubrjhysf)

I think this suggests that the moral concepts of good and bad have some independent existence, beyond the explicit training LLMs get. The Platonic Representation Hypothesis ([Huh et al., 2024](https://arxiv.org/abs/2405.07987)) argues that different models converge toward the same picture of the world as they get better at modelling it. My results suggest that the concepts of good and bad might be important enough (and useful enough) to be universal in any strong enough model.

Some caveats for this work:

* It is one dataset with one group of raters.
* A linear probe shows that the information is there, not that the model uses it.
* The smaller DINOv2 models are distilled from the largest one, which complicates the size trend.

If you're interested in reading more -

[GitHub repository](https://github.com/eliovi/moral_judgement_in_dinov2)[Full technical report (PDF)](https://github.com/eliovi/moral_judgement_in_dinov2/blob/main/docs/technical_report.pdf)

  
  
[Discuss](https://www.lesswrong.com/posts/Mrcmze6Db9i5ibamR/emergent-moral-judgment-in-visual-transformer-models#comments)
