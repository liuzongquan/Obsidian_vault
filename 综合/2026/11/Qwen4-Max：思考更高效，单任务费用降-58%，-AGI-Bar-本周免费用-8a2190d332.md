---
title: "Qwen4-Max：思考更高效，单任务费用降 58%， AGI Bar 本周免费用"
source: "赛博禅心"
category: "综合"
score: 85
published: "2026-11-16T12:47:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247522949&idx=1&sn=2b664affa5e33733724c102df10429d8"
tags: ["Qwen4-Max", "1M上下文", "费用降58%"]
---

# Qwen4-Max：思考更高效，单任务费用降 58%， AGI Bar 本周免费用

KOL转述阿里发布Qwen4-Max：2.4T总参71B激活MoE，上下文1M，单任务平均费用降58%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzNDQxOTU2MQ==&mid=2247522949&idx=1&sn=2b664affa5e33733724c102df10429d8)

## 内容

金色传说大聪明 2026-11-16 12:47 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3fa9a71a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdhIcRkVGKmE6QekG8xYkCg4raDhxbAQo6uiawUby195stjjrrCtZiadWavP12wsEia46h1ZHlXeaxD7kO0ZQewVgMPWic8W9Q3xmwk%2F0%3Fwx_fmt%3Djpeg)

欢迎来 AGI Bar，免费使用 Qwen4-Max

刚刚，阿里正式发布了 Qwen4-Max，这是 Qwen4 系列的第一款模型，上下文 1M，最大输出 393K**MoE 架构，2.4T 总参，71B 激活，原生视觉**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4da79f3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FjXSGuwJvpdgdia5iblmVnBGsmLibeKrHbeiaT0IHfSLuCuYbfjiaQmOicCDjxQOGic789fiaN3Ce6zykXOmicJfuJmcJ6D1hu5qw7FsVcN7LJ6cyEbibI%2F640%3Ffrom%3Dappmsg)

老规矩，这周 Qwen4-Max 在我的 AGI Bar 敞开用，**token 免费，开到 11 月 22 日**欢迎各位朋友来 AGI Bar，试试这款模型

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f801645a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FjXSGuwJvpdia9KFwYTgNXctmBxWjwGL4upOUASJgtjR5nRXLllruzUgibqXGK5bbstKTtLs3CfY6XHTJwo72p91WRlTHpibSZHZGq9ONMkfhFw%2F640%3Ffrom%3Dappmsg)

---

先看一下这个模型的成绩，在 Agent 编程方面，DeepSWE 拿到 `75.7`，Terminal-Bench 4.0 拿到 `48.5`（上一代 38.9），而在长程任务上，Agents' Last Exam 拿到 `46.7`（上一代 27.9）

而对于 WebDev Arena，是当前国模的最好成绩![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8e6a54a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdiaGd3m1ygDG2PynPxZ7NNicwDRvGlHqYUeccqlmrl5HUITcx5uVztOKTOlpX1sXQ5Le6dCE2GsVeCic0PazRSlq5PXEqMl6vENGI%2F640%3Ffrom%3Dappmsg)

其他的要点整理如下，首先看看：

* **更省**：每个 token 的激活参数比上一代少约 25%，同样的任务少用 24%–49% 的 token，单个任务的平均费用降了 58%
* **长任务分阶段交付**：先交一个能用的首版，再按反馈一版一版往上加
* **API 价格**：每百万 token 输入 10 元、输出 30 元，缓存命中 0.5 元（Qwen3.8-Max 是 12 元、36 元、1.5 元）
* **在哪用**：千问 AI 平台（接口兼容 OpenAI 和 Anthropic 的格式）、Token Plan，以及千问办公、Qoder CN、千问 App、Qwen Studio
* **开源**：Qwen4 的小尺寸模型会陆续开源

我先试了一下它看图的本事：给它两张应县木塔的照片，它可以在 Blender 里照着建出来

![左边是照片](https://wechat2rss.bestblogs.dev/img-proxy/?k=76a26a83&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdg0icWbRdRagX68k7k9owAeZRFJM4nqnVd5b7HTtUzacFxJlddKyvtpZ7UEzpSnyI1YXmDaRl46DOA2Lk5TWQDc2udM5y2BUI3M%2F640%3Ffrom%3Dappmsg)左边是照片

---

## 从游戏到新药

现在的模型能力上来了，做出一些 3D 的游戏不在话下，这里先给大家看一个没有皮肤的

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=815b36e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FjXSGuwJvpdiacxAecX3UK4iaStI9SejbbLo9B8H1HEDoG89CvRTVmukpXudr3n8iccLvYDrwdo6daAZCUWJ6Fd1Pvy7T6cKkQ4no1r46GFf60Q%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2d25d8b6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdhgOkr4toucQq9vOyepFzfnG5yqv55F7hpbicpOteXo7XnQv15kyWw8OVVmQJxVFWAFuWfT2fQSDt0IA9c17qFR81FXFaSYnyNU%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=53bf345b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdhnvWLUs3HUzUJUyX7xpM2vaHDgjwZdS4Nwme5EoYrwVXyNOWVKcPkchNiahAfF6wKCl1uj3F31b2V9gJWcEkVEKCa3A9eHJ4SE%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cdcdb0df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdiakUqycLts2XeBGLym081Y8jxmxH4bibKiaODsdRSfLKu1YPv4LhBCJbsXRXHHnBcn1jSYIIvRmVKq1FpyssUckMCzprIUWsRyCg%2F640%3Ffrom%3Dappmsg)

左右滑动查看 · 共 4 张

如果把这一个改成绑定上 Unreal 里面的资产，就可以是类似下面这个样子

Blender 也一样，它可以从建模一路做到渲染

在汽车产线上，它可以给零件写加工程序，一个工件的编程时间从 475 分钟降到了 `24 分钟`

接上万镜一刻，它可以把一条片子从分镜做到成片

在阿里自建、覆盖 721 个细分领域的 Work360 行业评测上，Qwen4-Max 比上一代提升了超过 10%

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cae7a32&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FjXSGuwJvpdjia7wsrbxAyqqibAx9LTvnQibXUeBKcXqhGEt5GruZlMIt1MwF5ibdtaHOPPrw4VfCmoH125ibDIIhmHicVImib74GsTnqib9bTMhBHbI%2F640%3Ffrom%3Dappmsg)

金融、法律和医疗的活，它交出来的东西都能查回出处

做投研时，它可以交出一份 Excel 底稿加一份 PPT，数字都能点回原始数据

给它 198 份乱七八糟的底稿，它可以整理出一份 86 页的尽调报告

一份带 1,433 张影像的危重症病历，它可以在一次对话中读完

跑长周期任务时，它会**先交一个能用的首版，再一版一版往上加**，就比如一个物理科普网站，它前后交了 14 个版本

这套能力也开源成了插件 Qwen-Live-Delivery-Plugin，首发支持 Codex CLI

阿里云也拿它来优化自己的资源调度

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2241cf6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdiaBZ4rj9AYicTWmMRPoBUvsjRom6DAtK89YYJekr6cWtbDRqWMARfqDlq1vOh3Qey7MhBLibGcB31AQmNlDiaeEa31dFqbk3zwibbM%2F640%3Ffrom%3Dappmsg)

科研这块，它可以连着跑 48 小时，自己设计并合成出一种新型冷却液

它还针对阿尔茨海默病设计了一个候选药物分子

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eaadac96&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdh20eSYyKlmuTpUQa28cKkQdhJuYliaPVd91via5NRbcNplFvYFcjIA3LKPaBH1zkhMDbtI2NBeB02HPD4ecbmlvicr4g8jC0IsiaU%2F640%3Ffrom%3Dappmsg)

在 Qoder 里，它可以直接做 Office 文档、网页和小游戏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e467199&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdhkibCricbx3WpeIVDVevgJ5tRrtibPQW254rxykReoPWHhiaDn1aN8qe5ibToBLPYTy9wDaniciaYqIBnnWtHS7Iia3ibV0TdiaZUBdUtb8%2F640%3Ffrom%3Dappmsg)

---

## Token 用量和价格都降了

同样的任务，Qwen4-Max 用的 token 更少，单价也更低，两样叠在一起，在阿里自建的行业评测 Work360 里，单个任务的平均费用从 26.58 元降到了 `11.16 元`

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e03f2d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FjXSGuwJvpdhYj7LjsqurnfYQTmRBgVAHDBoicqB4dWyXHA4BQibiaNPHpHT85xic6ibg50spP3sicXq1Xic3G8E8f7cGKiaaysbPCiav5Kib3U72nt5bk%2F640%3Ffrom%3Dappmsg)

价格方面，缓存命中降到了每百万 token `0.5 元`，大约是海外主流模型同类价格的 5%–10%

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=685cf99b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FjXSGuwJvpdj4Xbibdf4SLFjd8O84roWkTkl8icS7HdPfpq3ouJr5RDLZ3MFoGLzejhKNNvPvMfk2Uomk6NS9sYGNuQ65tsWKIL8nnCFSVBqibM%2F640%3Ffrom%3Dappmsg)

还得说一下，正式版默认用 High 档思考，做网页这类活，可以手动调到 Xhigh

---

## 激活参数少了四分之一

至于为啥能这么省，是因为 Qwen4-Max 换了一套新的 MoE 架构，2.4T 总参里每个 token 只激活 71B，比上一代少了约 25%

改动集中在三处：

**GDN + QSA**：每四层里三层用 Gated DeltaNet 压缩历史，一层用 Qwen 稀疏注意力按 block 挑上下文，长序列算得更省

**Gated Residual**：残差流扩成四条并行分支，用门控读写，训练更稳

**N-gram Embedding**：第二层按局部上下文查表，多花一点计算，换来更大的模型容量

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=adb64127&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FjXSGuwJvpdgibzHQzlK0RE4EzDia36qKsB1Y9a4hlLcGuXvjUL5dyQiaM7SkibyunheJftgnPKGw1axz3vh7f8VMSH9DFZZOcJGs48FOP8jDDBs%2F640%3Ffrom%3Dappmsg)

整个 2.4T 规模的预训练，loss 一路平滑下降，Base 模型的 BPB 也比上一代低了 5%–13%

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=672ced65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FjXSGuwJvpdgpMgvQREiaiaw2icibazJ8MiartiaZctBL7vmDFaoecJicVSeV6u4kpdib8xPhUvLLI2vHQBDfsSSyTzdXJ8beV7qkuVqDNxjbgWxtks4%2F640%3Ffrom%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=182b639f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FjXSGuwJvpdg9o1lMsSGuC07uZ6QxOsiaBWF4Xs2LMPZY3lPMhicoLL63ezmeAcLgtuBrW12uRnSTtnQfksjN1ichN5n2bZiaC5hFuIVp5PXXfx4%2F640%3Ffrom%3Dappmsg)

---

## 最后

这一款模型已经上线到了千问的 AI 平台，可以通过 API 或者是 Token Plan 来使用

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7027b730&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FjXSGuwJvpdiaGeJNFtp32YaLzT7JDox65QktmjUXMvPsFK9LNhHfVYX14HN9WIPq7m9bexTPdKiaHuj3lQTia0bhLJLcBGFtgOw43PTiafAxYibM%2F640%3Ffrom%3Dappmsg)

当然，也非常欢迎来到 AGI Bar，本周免费可用

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd2d43f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FjXSGuwJvpdhx6H1CInHev9YdtRYjmT8b5bCbJINv8YQ9y6UbtuxGITANNMDSekyWTAicIbibdjwGGzSicB70ZIcaxoxmKGNnjQZ5cmHyfiaD4c4%2F640%3Ffrom%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=66442cc7&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzNDQxOTU2MQ%3D%3D%26mid%3D2247522949%26idx%3D1%26sn%3D2b664affa5e33733724c102df10429d8)
