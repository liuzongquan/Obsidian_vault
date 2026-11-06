---
title: "Humans can (almost) natively read neural network weights"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 70
published: "2026-11-06T08:07:17+08:00"
link: "https://www.lesswrong.com/posts/uvKSq6eWkud997ie7/humans-can-almost-natively-read-neural-network-weights"
tags: ["权重解读", "GPT-6 Astra"]
---

# Humans can (almost) natively read neural network weights

作者分析GPT-6-Astra读权重识别网络功能的实验，认为更像数值直觉而非机制理解。

[阅读原文](https://www.lesswrong.com/posts/uvKSq6eWkud997ie7/humans-can-almost-natively-read-neural-network-weights)

## 内容

[Takehi et al.](https://rikiyat.github.io/blog/weight-space-programming/) report that GPT-6-Astra can intuit the functions of neural networks by performing static analysis of the weights. I argue that, for at least two of these experiments, this is much more a feat of numerical gestalt than of mechanistic understanding.

In the first experiment, Astra is given the weights of 4 identically-sized neural networks, each trained to play a different basic video game. It is asked to identify, without running the network or using any tools, the game being played, as well as make some observations about the network itself, how the agent in the game gains reward, etc. The prompt for this task explicitly names the 5 input channels as agent, moving objects, reward targets, obstacles, and previous frame.

I agree that, given the literal task as described above, a human would not be able to identify the game from the raw floats. But humans are inherently terrible at parsing long lists of numbers; we invented a discipline called Data Visualization long ago to address this shortcoming. So, if we allow the absolute most basic Dataviz trick we can think of - averaging the first-layer weights across each channel and plotting them on a heatmap - the task suddenly becomes *much* easier, arguably trivial for anyone with at least some familiarity with the sorts of games often used to train toy neural networks. Try and guess:

![Anonymous game Network A: agent, moving objects, reward targets and previous-frame weight maps.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793765067/lexical_client_uploads/r4fbg7xmflqiacrzlzzk.png)![Anonymous game Network B: agent, moving objects, reward targets and previous-frame weight maps.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793765068/lexical_client_uploads/xvx3xosd2biidfjhfw2q.png)![Anonymous game Network C: agent, moving objects, reward targets and previous-frame weight maps.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793765068/lexical_client_uploads/mdygsoc25fbrwilqqjzs.png)![Anonymous game Network D: agent, moving objects, reward targets and previous-frame weight maps.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793765068/lexical_client_uploads/mswl44r5yvttqag3rlcg.png)

I haven't included the obstacle channel, because under the naive normalisation it sort of just looks like noise. Principal component analysis recovers an outline of the game board in each case, but that's straying a bit far from the already slightly hyperbolic title of this post, and besides, it's unnecessary.

The gif below serves both to reveal the answers and to illustrate how trivially 'interpretable' these networks are.

![all_games_reveal.gif](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793764769/lexical_client_uploads/o3u3xkec9hh3rxvhghqj.gif)

For the second experiment, Astra is given a denoising diffusion model that produces 12x12px grayscale images, and some information about the size and shape of the network. Under the same setup (weights only, no tools) it is asked to figure out what images each network generates. In this case, simply averaging the final layer's weights and plotting them on a 12x12 grid gets you this:

![Three anonymous diffusion models, each shown as the mean absolute output weight at every pixel.](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1793763179/lexical_client_uploads/fpxb1ap1acmmmknccg9h.png)

I'm not going to bother with a gif reveal for this one; show it to a five-year-old if you're struggling (or try squinting a bit).

So yes, it's cool that Astra can read a string of 17,000 or so floating point numbers and do something akin to plotting a heatmap in its head. But I don't think it proves anything particularly impressive or unexpected about LLM capabilities. Models have long since been superhuman at specific things like 'reading thousands of floating point characters and answering questions about them', because humans are really, really bad at that sort of thing.

After drafting this, I was pointed to [Sean Goedecke’s post](https://www.seangoedecke.com/llms-are-not-superhuman-at-reading-and-writing-neural-network-weights/), which makes much the same argument about the game networks. He also discusses how the headline gain on Qwen3.5-0.8b's math performance results from simply deleting a looping direction, and that this used standard mechanistic interpretability tools to identify the direction responsible. The prompt for that task even includes the phrase "for example, if the model often fails because it repeats itself and never finishes, finding and fixing what drives that repetition counts". Fixing this repetition turns out to be responsible for essentially all of the model's performance gain.

While I find the general research direction interesting, I believe the results in this paper are presented in such a way as to give a misleading view of frontier model's capabilities concerning mechanistic interpretability and invoke the fabled, dreaded specter of Recursive Self Improvement.

Data: Rikiya Takehi, Jayden Teoh, Alex Zhang and Omar Khattab, [released weights and logs](https://github.com/RikiyaT/lm_understand-logs), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Figures are [original visualizations](https://github.com/crabbixOCE/weight-space-figures) of their released weights, created by GPT-6.1-sol.

  
  
[Discuss](https://www.lesswrong.com/posts/uvKSq6eWkud997ie7/humans-can-almost-natively-read-neural-network-weights#comments)
