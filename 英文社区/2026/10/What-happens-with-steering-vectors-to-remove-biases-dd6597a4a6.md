---
title: "What happens with steering vectors to remove biases?"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 77
published: "2026-10-27T17:25:28+08:00"
link: "https://www.lesswrong.com/posts/epyjNvwuivorAFeBM/what-happens-with-steering-vectors-to-remove-biases"
tags: ["steering vectors", "ActAdd", "去偏实验"]
---

# What happens with steering vectors to remove biases?

作者在Colored-MNIST上用ActAdd等steering向量方法做去偏实验，报告各方法测试准确率对比。

[阅读原文](https://www.lesswrong.com/posts/epyjNvwuivorAFeBM/what-happens-with-steering-vectors-to-remove-biases)

## 内容

Getting back in the safety field after 4 years feels great. I had a paper on concept distillation where I showed how steering vectors based method did'nt help to debias model since the concepts itself are understood wrongly [[Concept distillation](https://proceedings.neurips.cc/paper_files/paper/2023/hash/c9450295fd667740a39a68148fc17f6e-Abstract-Conference.html), NeurIPS 2023].

I am so happy to see the steering vectors work picked up in interpretability and was curious to see how methods like [ActAdd](https://arxiv.org/abs/2308.10248) would work in this debiasing setting?

So, I apply ActAdd to debias a model.

Consider [Colored-MNIST](https://www.kaggle.com/datasets/youssifhisham/colored-mnist-dataset) setting (age-old) where a model is trained on digits in a specific color always (say it sees zeros always in red). What would you expect to happen? It learns to associate digit with a specific color (sees red, says zero)! Now when such model is tested on reversed color digits, it fails badly (nearly zero accuracy).

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793090808/lexical_client_uploads/avl5qilnwm61s9db1g1a.png)

Classifier learns to associate color with digits during training; in test, gets zero accuracy.

How to debias this model using steering vectors?

We can find directions of color red or simply color and steer model activations away from this direction simply. Lets try it out.

Results (will be discussed one by one below)

| Method | Mean Test Accuracy (3 seeds) |
| --- | --- |
| Base model | 0.0 |
| Base model on grayscale inputs | 16.9 |
| ActAdd, single pair ([notebook](https://colab.research.google.com/drive/1x5EmvAdVmmHvOOd1jxvODj233wbvbl1U)) | 21.4 |
| Random vector, same norm | 19.0 |
| Project out the mean-diff direction | 9.4 |
| Concept loss based steering (w/o teacher) | 27.0 |
| Concept loss based steering (with concepts from larger model) | 41.8 |

Add-add adds difference between positive (here red color) vs negative (here random blobs) activations to the model layer and steers the activations with this transformation (read og paper for more details)

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793091456/lexical_client_uploads/j9fusnyndbpplkmgnu1w.png)

This can correlate with biased concepts; I did a controlled experiment in my NeurIPS work where I checked cosine distance of CAV\_red (trained with red patches vs random - random color blobs) with activations of red-patches vs red-zeros.

What would you expect?

cs('red', CAV\_red) < cs('red\_zeros', CAV\_red)

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793091608/lexical_client_uploads/j9zaghxd1tg5vrivxlqu.png)

CAV\_red was closer to red\_zeros activations over red patches which meant model confused red with red-zeros.

If you steer using such a CAV you are essentially steering in model's confused concept direction (red\_zeros not red). This confound could be overcome with the use of a teacher or large unbiased model for concepts.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793092632/lexical_client_uploads/v4tnpupizecy9sqqqq28.png)

But the next question was how to map these CAVs from teacher to student?

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793092639/lexical_client_uploads/ibaxammuatxopqjsmcds.png)

I used a simple mapping module for it.

I used a small auto-encoder to map teacher's Concept activations for concept set of interest to student's activations and trained for just a few epochs (just enough to not overfit - check [paper](https://arxiv.org/pdf/2311.15303) for details).

Next, I learned CAVs in mapped teacher space and use these CAVs to debias student.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793092779/lexical_client_uploads/ubqmznncdcdqndxvz4fx.jpg)![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793092854/lexical_client_uploads/dgp1r9jymutlm9tspxjt.jpg)

Full pipeline below:

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793092808/lexical_client_uploads/ad8uwletnqxeavi0bg3d.png)

Thus, a teacher could be used to debias a model using concept activation based steering and a loss.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793092920/lexical_client_uploads/wppbwshyn5er8gzyld08.png)

I would direct readers to read the [paper](https://arxiv.org/pdf/2311.15303) for more details.

Thanks for reading!

Code in <https://github.com/avani17101/CD/tree/cd_actadd_comparison>

  
  
[Discuss](https://www.lesswrong.com/posts/epyjNvwuivorAFeBM/what-happens-with-steering-vectors-to-remove-biases#comments)
