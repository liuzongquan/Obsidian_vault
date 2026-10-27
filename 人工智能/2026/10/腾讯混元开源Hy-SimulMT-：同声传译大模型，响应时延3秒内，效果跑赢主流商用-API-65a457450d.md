---
title: "腾讯混元开源Hy-SimulMT ：同声传译大模型，响应时延3秒内，效果跑赢主流商用 API"
source: "魔搭ModelScope社区"
category: "人工智能"
score: 84
published: "2026-10-27T20:21:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515004&idx=1&sn=27c6663bbef7cdfe9055c8fdd07c8e1a"
tags: ["Hy-SimulMT", "同声传译", "3秒时延"]
---

# 腾讯混元开源Hy-SimulMT ：同声传译大模型，响应时延3秒内，效果跑赢主流商用 API

腾讯混元开源中英同声传译大模型Hy-SimulMT，响应时延约3秒，支持实时音色克隆，评测超过多数商用API。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515004&idx=1&sn=27c6663bbef7cdfe9055c8fdd07c8e1a)

## 内容

魔搭ModelScope社区 2026-10-27 20:21 河南

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d8e9a17e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZS6tiaWWwRy2LP4K5N16EjCOZWWcVmzRGlvuUdkgFWdVBxkXOkSNFt5V3onpW7kHI6M2M515aTPGm8vQEnonwVTbdWJaCqShCRo%2F0%3Fwx_fmt%3Djpeg)

腾讯混元开源同声传译大模型Hy-SimulMT：响应时间仅3秒，翻译质量媲美人类专家，支持中英实时互译及音色克隆。

10 月 26 日，腾讯混元开源同声传译大模型 Hy-SimulMT，具备低时延、高准确率的特点，支持中英语言之间语音到语音实时翻译——说话人的音频可以实时输入到 Hy-SimulMT 模型中，模型会边听边译，实时给出译文和语音，并支持实时音色克隆，可以高度还原说话人声音和语气。

低时延是模型的一大亮点，混元同声传译大模型 Hy-SimulMT 的响应时间实测在 3 秒左右，人类专业译员平均水平在 4-5秒。测评结果显示，该模型的翻译效果超过了市面上主流的开源同传模型，甚至超过大部分的商用同传 API。

开源地址： 

* 模型合集：

  <https://www.modelscope.cn/collections/Tencent-Hunyuan/Hy-SimulMT>
* 代码仓库：

  <https://github.com/Tencent-Hunyuan/Hy-SimulMT>

**01**

**中英双向同传效果**

Hy-SimulMT 支持中文与英文双向同声传译，在输出翻译内容的同时兼顾语音播报效果，并支持多说话人场景下的音色克隆。

中文—英文同传效果：

英文—中文同传效果：

以下示例涉及三位说话人，Hy-SimulMT 可分别克隆不同说话人的音色：

**02**

**公开基准：兼顾翻译质量与低延迟**

在业界常用的长音频开源评测集 RealSI 上，Hy-SimulMT 展示出了较好的同传翻译效果，见下图：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eb1259bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZSSV99gCzyow4JqtoDY9s7SZhnq57kTCs0bZHJ33pBHHPCuI7YPTldvFrKa4r4kagWs242eaJIcC32V6ibnf4kbtPRNGZK0WfBY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

横轴里的 StreamLAAL 表示同传翻译的延迟指标，反映的模型输出翻译结果相比输入音频的延迟秒数，越低越好。纵轴表示翻译质量，使用 GPT6.1-Sol 进行打分，越高越好。Hy-SimulMT 能做到延迟最低的情况下，效果达到开源模型最佳，甚至超过大多数商业 API。

在短音频测试集上，Hy-SimulMT 也有较好表现：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7f85268e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSLD70masKicCjMmyWRbwicu54OhHsrdSMRiaoqS6o4pKLO7CXJicTO9oQTEYuGicZSiclVSJc6YmYlVtXE0a9qoXM5OtWReW7ceoLYQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**03**

**与人类同传专家对比**

为了进一步评估 Hy-SimulMT 在真实场景中的表现，腾讯混元团队在合规允许范围内收集了近期公开的中文和英文音频，覆盖软件与 AI、医学、制造与能源、自然科学、农业与食品、商务管理、法律、教育、文化与文旅、体育与生活共十个领域，包括演讲、访谈和会议等多种场景。

除 Hy-SimulMT 外，评测还邀请了 6 位具有多年实战经验的人类同传专家参与，其中 3 位拥有 CATTI 一级口译证书，3 位拥有 CATTI 二级口译证书。测评从翻译质量和同传延迟两个维度，对模型与人类专家的同传结果进行比较：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e3151eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSIvGjOk1mFB7JjQrbuxzE8sofqfN3JsKvJrqS6jRjzZ44kWI7kfbNPFdiaibE047ia1fl7SbfEBpJiaUpfWjFF8FbUWaVkbw1mqBg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

在本次测试数据和评测设置下，Hy-SimulMT 的翻译质量达到参与测评的人类同传专家水平，同时取得了更低的翻译延迟。

公开基准与真实场景对照结果表明，Hy-SimulMT 在长短音频、中英双向翻译和多说话人场景中均兼顾了翻译质量与响应速度，为会议、访谈和演讲等实时跨语言沟通提供了新的开源方案。

**04**

**本地部署与推理**

Hy-SimulMT 可通过 vLLM 加载模型，由官方 SimulInfer 提供网页、音频文件上传和实时 WebSocket 接口。

### 模型下载

```
pip install modelscope  
modelscope download --model Tencent-Hunyuan/Hy-SimulMT-30B-A3B \  
  --local_dir Tencent-Hunyuan/Hy-SimulMT-30B-A3B
```

### vLLM 与 SimulInfer 部署

在执行模型下载命令的目录中，克隆官方项目并启动服务：

```
MODEL_DIR="$PWD/Tencent-Hunyuan/Hy-SimulMT-30B-A3B"  
git clone https://github.com/Tencent-Hunyuan/Hy-SimulMT.git  
cd Hy-SimulMT/SimulInfer  
bash deploy.sh --install-server --model "$MODEL_DIR"
```

部署脚本会在独立环境中安装依赖、准备模型，依次启动 vLLM 和 SimulInfer。默认模型服务端口为 `8800`，网页与 API 端口为 `8080`。如需两卡部署，在启动命令末尾添加 `--gpus 0,1 --tensor-parallel-size 2`。

### 使用本地服务

等待终端出现 `Ready: http://127.0.0.1:8080/\` 后，在浏览器中打开该地址，选择翻译方向，上传音频或开启麦克风。远程使用麦克风需通过 HTTPS 访问；语音输出及语音克隆需另行配置 TTS 服务。

也可以在另一个终端中上传音频，流式获取翻译结果：

```
curl -N http://127.0.0.1:8080/translate/stream \  
  -F direction=en-zh \  
  -F file=@audio.wav
```

```
将   
audio.wav  
 替换为本地音频文件，en-zh  
 表示英译中，中译英改为 zh-en  
。
```

点击阅读原文，即可跳转模型链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://www.modelscope.cn/collections/Tencent-Hunyuan/Hy-SimulMT)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8313df4b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247515004%26idx%3D1%26sn%3D27c6663bbef7cdfe9055c8fdd07c8e1a)
