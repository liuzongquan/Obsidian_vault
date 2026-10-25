---
title: "MOSS-Image 模型生态：魔搭支持在线训练、量化部署与 8 步生图，社区拓展图像编辑"
source: "魔搭ModelScope社区"
category: "综合"
score: 80
published: "2026-10-25T18:10:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247514939&idx=1&sn=7959096b77b41a4ba4e0fcdaf802ece2"
tags: ["MOSS-Image", "EntroPack量化", "8步生图"]
---

# MOSS-Image 模型生态：魔搭支持在线训练、量化部署与 8 步生图，社区拓展图像编辑

魔搭社区为MOSS-Image提供在线推理、LoRA训练、EntroPack多档量化与8步加速，社区扩展图像编辑。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247514939&idx=1&sn=7959096b77b41a4ba4e0fcdaf802ece2)

## 内容

魔搭ModelScope社区 2026-10-25 18:10 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49883675&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZSDkrHMEseoiaia9QpcXJefCUic0wzD7QDPRiceicIibIprOkCA5eY2qibibtsiahf23NhwIncD3A71LEajEwu1AjPGMB9byszm4nibJyA8U%2F0%3Fwx_fmt%3Djpeg)

围绕 MOSS-Image，魔搭社区已提供在线推理与 LoRA 训练，DiffSynth-Studio 支持本地推理和训练，并进一步提供 EntroPack 量化、Pipeline 编译加速及 OPD 蒸馏 LoRA

**01**

**引言**

10 月 16 日， OpenMOSS 团队开源图像生成模型 MOSS-Image，同步发布 Base 和 SFT 两个版本。模型采用 5B 参数 DiT 主干，支持最长 4096 Token 的文本条件与结构化 JSON Layout 控制，面向中英文文字渲染和复杂版面生成。  
围绕 MOSS-Image，魔搭社区已提供在线推理与 LoRA 训练，DiffSynth-Studio 支持本地推理和训练，并进一步提供 EntroPack 量化、Pipeline 编译加速及 OPD 蒸馏 LoRA。  
社区开发者也在通过微调扩展图像编辑能力，让模型从基础文生图走向更多定制任务。  
**开源地址：**  
**官方模型：**  
<https://modelscope.cn/collections/openmoss/Moss-Image>  
**EntroPack量化模型：**  
<https://www.modelscope.cn/models/DiffSynth-Studio/MOSS-Image-EntroPack>  
**8步加速 LoRA 模型：**  
<https://modelscope.cn/models/DiffSynth-Studio/MOSS-Image-SFT-TurboLoRA>  
**社区编辑模型：**  
<https://www.modelscope.cn/models/ChenkinLab/Moss-Image-Edit>

**02**

**模型生态：从在线体验到本地开发**

模型权重开放之后，部署显存、生成耗时和定制训练成为实际使用中的关键问题。围绕这些需求，魔搭社区提供了在线体验、量化部署、推理加速及训练工具，社区开发者则进一步探索模型的能力扩展。

**03**

**在线推理和训练**

魔搭 AIGC 专区目前已支持 MOSS-Image-SFT 的免费在线推理和 LoRA 训练，上传你的数据集，即刻体验模型的强大生成能力，也可上传数据集开展模型微调。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a421ec38&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSE9uFxsNhtGlZtia4m4FK6vModcNHxLlp6iaKOkOwzJniap9ySrZic1HzWfJdTAicPicLPVcWXlaVicz6dTl2rNkswBzDSib9PdsOVwaY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**04**

**EntroPack 量化压缩：降低部署显存需求**

基于通用量化框架 EntroPack， 魔搭社区为开发者提供了超多档位的量化模型版本。最小的 3.5 bit 量化模型最低仅需 4 GB 显存即可运行，质量最高的 6 bit 与 7 bit 量化模型与 bf16 的非量化版本出图基本一致，还可以享受到 INT8 推理加速。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1e8d36f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRuPpQu0Q2rIPXFEM0zsTIoR8MRqn11hkiav3TbFZeVepSibiaAFGjlGxTxUkIDWZ4JicKJ8UANAoX1Bc9DsKbwDicocZPcPQzgzpow%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**模型链接：**  
<https://www.modelscope.cn/models/DiffSynth-Studio/MOSS-Image-EntroPack>

**05**

**推理加速：量化计算与少步蒸馏**

MOSS-Image 的加速方案覆盖两个方向：减少每一步的计算耗时，以及减少生成所需的采样步数。  
在计算侧，基于EntroPack 的 INT8 量化后端和 DiffSynth-Studio 的高效 Pipeline 编译技术，可实现MOSS-Image 的近两倍推理加速。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3fe06d67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZS4rsW0tuFTdRhrkAaQGSAvSzsCTLc1cQovjicBgEo8QhSr7VHxIwdTUfD7ibvPsnFekGwEENO2T5uHnBpOp1gQWiaXMddGKg1DPU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**推理脚本：**  
<https://github.com/modelscope/DiffSynth-Studio/blob/main/examples/moss_image/model_inference/MOSS-Image-EntroPack.py>  
在采样侧，DiffSynth-Studio 团队利用 OPD（On-Policy Distillation）训练了 MOSS-Image-SFT 的蒸馏加速 LoRA，使 8 步推理的生成效果逼近底座 50 步推理的效果。  
利用 DiffSynth-Studio 的 OPD（On-Policy Distillation），我们训练了 MOSS-Image-SFT 的蒸馏加速 LoRA 模型，让 8 步推理的效果逼近 50 步推理的效果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=097d620d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRZY9Od0KNyJWscnYc2eSTMSdI9AAkEVXfpQe9mYiawfichaSjMJibdMlib9zDSH5FicWFrRTJADakkWZubgAk7HcTHoM8wnzcMZ7bo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**模型链接：**  
<https://modelscope.cn/models/DiffSynth-Studio/MOSS-Image-SFT-TurboLoRA>

**06**

**本地推理和训练**

DiffSynth-Studio 目前已支持 MOSS-Image 的推理和训练，为需要本地部署、模型微调和工作流集成的开发者提供工具支持。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a72d3f95&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQlicWAsBHbZgVWZLGj5VGI7l3GOHmvcIQ5EQfEUsaiaeROwhQickmjoVPA8wVprAaB1ibf8oxbAiblb7OpADSSw1u5gViccIFkIFAQ8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**使用文档：**  
<https://diffsynth-studio-doc.readthedocs.io/zh-cn/latest/Model_Details/MOSS-Image.html>

**07**

**社区扩展：从文生图到图像编辑**

除了部署和加速，社区开发者也在通过 LoRA 探索新的任务能力。例如，ChenkinLab 发布了 MOSS-Image 图像编辑模型，通过定制训练扩展基础文生图模型的用途。  
**模型链接：**  
<https://www.modelscope.cn/models/ChenkinLab/Moss-Image-Edit>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=abf7f1fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTsefKlRCxNCtgp7sYNWvzD9dyCXSF2LJVksicZU0Z11Z3Uic5gqp0S4nhPVKMNXxibUc66Xes2mpwPoAYywpQ4svl02eWNsLGxus%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MOSS-Image 是一个极具潜力的图像生成模型，我们欢迎开源社区的开发者一起探索，一起期待未来图像生成技术的进一步发展！

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3e808d9a&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247514939%26idx%3D1%26sn%3D7959096b77b41a4ba4e0fcdaf802ece2)
