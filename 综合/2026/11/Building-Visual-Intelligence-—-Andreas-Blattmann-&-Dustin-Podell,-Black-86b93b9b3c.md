---
title: "Building Visual Intelligence — Andreas Blattmann & Dustin Podell, Black Forest Labs"
source: "Latent Space"
category: "综合"
score: 84
published: "2026-11-17T05:28:46+08:00"
link: "https://latent.space/p/bfl/"
tags: ["FLUX 3", "Black Forest Labs", "视觉智能"]
---

# Building Visual Intelligence — Andreas Blattmann & Dustin Podell, Black Forest Labs

BFL创始人谈FLUX 3联合训练图像、视频与音频信号，构建视觉智能与世界模型。

[阅读原文](https://latent.space/p/bfl/)

## 内容

*This episode is sponsored by Deepgram.* [*Try Deepgram for voice agents*](https://deepgram.com/contextiseverything?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) *that truly understand your context!* [*#contextiseverything*](https://deepgram.com/contextiseverything?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)

Not many people know that Stable Diffusion is why I went fulltime into AI (I aptly titled [Multiverse, not Metaverse](https://latent.space/p/multiverse-not-metaverse/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) to call out Zuck’s mistaken investment). It turns out that **Dustin Podell** also had the same aha moment - quitting his day job when the model came out. But we took very different paths… I stuck to what I knew in human content creation, and Dustin immersed deep into AI content creation with **Andreas Blattmann**, co-inventor of Latent Diffusion and the rest of the world-leading imagegen crew at Stability AI. Stability fell apart, but [Anj Midha](https://www.youtube.com/watch?v=dCX4PE2HxMs&t=1s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) helped the core group spin out to BFL, which immediately built an incredible new imagegen model in the Flux series. **But why are they now going into video and world models?**

Andreas gives an example you can try with one hand. If somebody tosses you a ball, your hand starts moving before the ball reaches you. You can do that without being able to write down the trajectory. When he talks about building **visual intelligence**, that’s the kind of knowledge he means. A still can show you where the ball is. A video shows you how it got there. The sound of impact can tell you when it hit something, even if the camera missed the contact. That’s BFL’s argument for training FLUX 3 on the three signals together. [BFL’s FLUX 3 release](https://bfl.ai/blog/flux-3?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)

![](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/349354cd-819f-4893-a1cf-c7bae8662f05/flux3-strip.jpg?t=1794863695)

*The horse in motion is one of the FLUX 3 examples we show in the intro. The audio examples are worth playing with the sound on.* [FLUX 3 Video](https://bfl.ai/blog/flux-3-video?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)

## What a moving camera teaches you

Suppose the camera starts in front of a person and pans around them. At some point the model owes you the back of their head. Andreas thinks ordinary two-dimensional video contains a great deal of evidence about what objects look like from other angles. That doesn’t settle whether a model “understands physics,” a point we go back and forth on. It does give you a much better test than asking whether one frame looks convincing.

There’s a good engineering example late in the episode. Sharpen each frame of a clip independently and each frame might look terrific. Hit play and the extra detail can shimmer, because the upscaler made a slightly different decision every time. BFL derives its video upscaler from the same FLUX 3 backbone. Temporal consistency matters even when all the user asked for was a higher-resolution file.

## What’s worth spending training compute on?

One of the questions I had for them was whether autoregression was taking over image generation. Andreas gives the other side its due. An autoregressive model can learn from all the tokens in a training example at once. On the diffusion side, the team can distill a long sampling process down to a handful of steps. Which advantage matters depends on whether you’re paying to train the model or waiting for an image to finish.

Dustin’s early Kontext experiment is a nice example of how they decide where to invest. He suspected an image model that could *draw* a dog wearing a hat already knew something about where hats go. He and a colleague collected a small set of photos labeled with relationships. A training run of a few hours got the model to put a logo on a shirt. It was rough, but it was enough to take to the next offsite. The team then spent months on the data and the model. [FLUX Kontext examples](https://bfl.ai/models/flux-kontext?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)

My favorite user story comes near the end. People were feeding FLUX old, degraded family photos, restoring them, then showing the pictures to their families. Dustin says he hadn’t predicted that use. After talking about preserving somebody’s identity across edits and across frames, it’s a lovely example of who actually notices if you get it right.

## Show notes

* BFL explains what a still image, a moving camera and a soundtrack each contribute during training. [FLUX 3 launch and research overview](https://bfl.ai/blog/flux-3?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)
* Watch and listen to the results of generating video and sound together. [FLUX 3 Video demos](https://bfl.ai/blog/flux-3-video?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)
* See how the lab teaches a model to make a requested change while preserving the rest of an image. [FLUX Kontext examples](https://bfl.ai/models/flux-kontext?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)
* **Andreas Blattmann** co-created Stable Diffusion and co-invented the latent diffusion method behind it. [Guest bio](https://raais.co/speakers-2025-andreas-blattmann-black-forest-labs?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) · [Original research](https://ommer-lab.com/research/latent-diffusion-models/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)
* **Dustin Podell** led FLUX Kontext and was the lead author of SDXL. [Dustin’s project credits](https://dustinpodell.com/about/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) · [FLUX Kontext](https://arxiv.org/abs/2506.15742?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) · [SDXL](https://arxiv.org/abs/2307.01952?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)
* The first Latent Space essay grew out of the Stable Diffusion release. [Multiverse, not Metaverse](https://latent.space/p/multiverse-not-metaverse/?utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv)

## Chapters

[0:00](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=0s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Host introduction  
[3:39](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=219s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Cold open  
[4:23](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=263s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Black Forest roots  
[9:23](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=563s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Dustin’s path  
[17:04](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=1024s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Visual intelligence  
[27:38](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=1658s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Inside SDXL  
[33:59](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=2039s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Learning motion  
[39:57](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=2397s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Flow matching  
[46:57](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=2817s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Starting BFL  
[50:36](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=3036s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Deepgram sponsor break  
[51:43](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=3103s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Early use cases for FLUX  
[54:58](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=3298s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Editing with Kontext  
[1:03:15](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=3795s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Training data  
[1:07:32](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=4052s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Testing an edit  
[1:13:12](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=4392s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Autoregression  
[1:20:50](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=4850s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) World action models  
[1:30:08](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=5408s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Robotics in 2027  
[1:32:16](https://www.youtube.com/watch?v=8cGfJOU3AlQ&t=5536s&utm_source=latent.space&utm_medium=ainews&utm_campaign=lsbeehiiv) Who uses FLUX?
