---
title: "RadixArk 开源 DaisyRose-27B：Qwen3.8-27B 的纯 RL 增强版，提升编程与长程 Agent 能力"
source: "魔搭ModelScope社区"
category: "人工智能"
score: 82
published: "2026-11-19T17:12:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515905&idx=1&sn=6a4e1138f6cc2dd057e2a256614760ef"
tags: ["DaisyRose-27B", "纯RL", "Qwen3.8-27B"]
---

# RadixArk 开源 DaisyRose-27B：Qwen3.8-27B 的纯 RL 增强版，提升编程与长程 Agent 能力

RadixArk 开源基于 Qwen3.8-27B 纯强化学习后训练的多模态模型 DaisyRose-27B，用 144 张 H200 训练 18 天提升长程 Agent 能力，Terminal-Bench 4.1 达 12.0%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515905&idx=1&sn=6a4e1138f6cc2dd057e2a256614760ef)

## 内容

魔搭ModelScope社区 2026-11-19 17:12 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=81ffc38c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQePA4Tia58nzKGlOrPa1A1Kn2jOkEoo36fm3bYD4ichabmJ9QV0Su2YwoqMXdsBs7SOOkxiaMdicQya9mdflPckib5UeGAkbIRlPmI%2F0%3Fwx_fmt%3Djpeg)

RadixArk 开源基于 Qwen3.8-27B 纯 RL 增强的多模态模型 DaisyRose-27B，通过 144 张 H200 GPU 训练 18 天显著提升编程与长程 Agent 能力，支持 256K 上下文及 Apache 2.0 协议免费商用。

RadixArk 开源首款模型 **DaisyRose-27B**，这是一个基于 Qwen3.8-27B 的多模态推理模型，重点提升长程 Agent 任务能力。本次后训练仅使用强化学习，不进行监督微调或蒸馏，围绕约 **1,200 个精心筛选的长程 Agent 任务**，使用 **144 张 H200 GPU 训练了 18 天**。

训练通过摘要机制处理累计长度可达 **百万 token** 的任务会话。在公布的评测中，DaisyRose-27B 的 Terminal-Bench 4.1 pass@1 达到 **12.0%**，并在多项编程、推理及指令遵循基准上较基座取得提升。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b60f2b1b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZRfuJ7icA40vZnRTvPeWmGBCGL7w1nSlEmaiblGtzWKWuc6ibERanIMFDxampKkLz3SuYXVOjaJfhNwpyuicU3ucW4feSOxb5hJo3M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

DaisyRose-27B 保留了基座模型的架构、分词器、对话模板、图像理解能力和 **256K token 上下文窗口**，可作为现有推理与后训练流程中 Qwen3.8-27B 的替代模型。本次采用 **Apache 2.0 协议**开源，提供 BF16 模型权重，以及 FP8、NVFP4 两种量化版本。  
**开源地址：**

* FP16：

  <https://modelscope.cn/models/RadixArk/DaisyRose-27B>

* FP8：

  <https://modelscope.cn/models/RadixArk/DaisyRose-27B-FP8>

* NVFP4：

  <https://modelscope.cn/models/RadixArk/DaisyRose-27B-NVFP4>

**01**

**高质量训练数据**

RadixArk 与 EigentAI 合作，从涵盖机器学习、软件工程、科学等领域的任务池中，将数千个候选任务筛选为约 **1,200 个训练任务**。筛选主要围绕三个方面：任务能否暴露基座模型的具体错误，是否需要长程推理与执行，以及奖励是否真实反映任务完成情况。  
首先，每个任务都针对基座模型的薄弱环节设计。团队先运行 Qwen3.8-27B，观察其失败方式，再重新设计任务，使目标错误能够被明确暴露，并将成功率调整到适合学习的区间，避免任务过于简单或几乎无法完成。  
其次，每个任务包含多个相互依赖的问题，需要模型跨阶段推理、规划和执行。较长的一次尝试可以持续 **1.5 小时**，涉及 **超过 100 次工具调用**，累计输出 **超过 256K token**。这些任务要求模型在持续操作中保持目标，利用前面获得的信息完成后续步骤，而不只是给出一次正确回答。  
最后，团队逐一审核任务及模型尝试，检查是否存在“不真正解决问题也能获得奖励”的漏洞。发现奖励利用或任务设计缺陷后，在训练前修复或移除相关任务，减少模型学习错误捷径的机会。

**02**

**高效训练后端**

DaisyRose-27B 使用开源强化学习框架 **Miles**，采用全异步训练方式，使 Agent 执行任务与训练器更新模型能够并行进行，互不等待。144 张 H200 中，**128 张用于 Agent 推理，16 张用于训练**；每个训练步骤结束后，新权重同步回推理侧，供后续任务使用。  
RadixArk 的内部训练后端针对 Agent 任务进行了优化。这类训练需要处理少量但非常长的会话，执行框架通过摘要机制，将总长度可达 **百万 token** 的会话组织成多条训练轨迹。这里的百万 token 指整个任务会话的累计长度，模型的原生上下文仍为 **256K**。  
在本次基于 Qwen3.8-27B 的 H200 训练中，内部后端的模型浮点运算利用率（MFU）达到 **37%**，对照的 Megatron 开源训练器为 **16%**，约为其 **2.3 倍**。按这一效率计算，完成相同训练工作所需的 GPU 时间减少约 **57%**。  
团队还在其他 MoE 模型上测试了后端效率。在 GB300 上，Qwen3.6-35B-A3B 的 MFU 达到 **16.1%**，对照为 2.6%，约为其 **6.2 倍**；约 300B 参数的 GLM-5.3-Flash 达到 **11.7%**，对照低于 1%，提升超过 **10 倍**。这两组结果反映的是训练后端在其他模型上的效率。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aec7b523&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSz36l58dqkGtmib4aVtViaslxJ6HR9H9aBqgLQkrN7Ae1H8fR9GuGyXvCcOMR6icfPVOgfr084lyHPnqJlD2mSSPWMoBYXBd9icsk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

将 Agent 执行时间计入后，正式训练的端到端吞吐达到 **16,800 token/s**。这一结果对应 144 张 H200、256K 上下文及本次训练数据；按开源训练器的训练速度估算，同次训练的端到端吞吐约为 **8,300 token/s**，两者相差约 **2 倍**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=30841912&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZT2NelNJFWeGokwwOBgORwQUGXg3BmibqlFZucLbGzEmicjGSCsYL5o95jAYIWA3k8skWHO4ic1B1lwibk4cU136Kdkic8llx2q9pEE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

整个 **18 天**训练期间，后端的速度与利用率保持稳定。按训练步骤统计，吞吐中位数为 **19,300 token/s**，MFU 中位数为 **37%**；开源训练器可比实验的参考值分别为 13,500 token/s 和 16%。这里的训练步骤吞吐不包含与前述端到端指标相同的 Agent 时间口径，两者应分开理解。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d75161e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTBvw0gMBqSwibfRS0iaZ6ZpMV4x00t0kiccoDDnpG6n5ND2o60Vw70KyTR0Y8KibvCibpjYTMBdLicgRgDc8wXP5vtYUNGYnweB1MVQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

本次正式训练累计使用约 **63,000 GPU 小时**。

**03**

**稳健的沙箱服务**

每次 Agent 尝试都需要一个新的任务环境副本，用于执行命令、编辑文件和评估结果。RadixArk 基于开源项目 **AgentENV** 构建沙箱服务，并向该项目贡献修复，以支持长时间、高并发的 Agent 训练。  
从 9 月中旬到 11 月中旬，整个项目累计运行约 **944,000 个沙箱**，峰值并发达到 **1,566 个**。服务从单机扩展至最多 **12 台机器**，期间进行了 **10 次升级**，其中绝大多数发生在训练运行过程中。  
九周内，沙箱创建成功率约为 **99%**。经过持续修复，包括处理内存不足导致环境卡死等问题，10 月下旬以后，创建成功率超过 **99.95%**。这一指标衡量的是任务环境创建的可靠性，而不是模型完成任务的成功率。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=028d2152&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZS5sIOGiaaAE5vVG9XtSQRotnSCia2ELflCjZaex2Rmib7gaJsOOMtXqQSRP8Bp4pYIehCBPDmm4xw69Z9zRYLKPMv7Jq8yBRniaQQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

相比主流云沙箱供应商提供的同等沙箱，项目的沙箱云基础设施成本降低约 **80%**。其中一个关键做法是按实际使用量动态分配内存：任务申请的内存往往高于实际占用，动态分配能够提高每台机器承载的沙箱数量。这一成本降幅仅针对沙箱基础设施，不包括 GPU 训练费用。

**04**

**本地推理**

DaisyRose-27B 推荐使用 SGLang 部署，并通过 DSpark 投机解码加速生成。模型提供 BF16、FP8 和 NVFP4 三种权重。支持 H200、B200、GB300、RTX PRO 6000、RTX 5090 及 DGX Spark 单卡推理。

### 模型下载

安装 ModelScope，根据硬件选择一种主模型权重下载，无需同时下载三个版本：

pip install modelscope

# BF16

modelscope download RadixArk/DaisyRose-27B \

  --local-dir RadixArk/DaisyRose-27B

# FP8

modelscope download RadixArk/DaisyRose-27B-FP8 \

  --local-dir RadixArk/DaisyRose-27B-FP8

# NVFP4

modelscope download RadixArk/DaisyRose-27B-NVFP4 \

  --local-dir RadixArk/DaisyRose-27B-NVFP4

开启 DSpark 还需下载独立草稿模型，三种精度的主模型使用同一草稿权重：

modelscope download RadixArk/Qwen3.8-27B-DSpark \

  --local-dir RadixArk/Qwen3.8-27B-DSpark

### SGLang 部署

在已安装 Docker 和 NVIDIA Container Toolkit 的 Linux 环境中，拉取包含 DSpark 支持的 SGLang 镜像：

docker pull lmsysorg/sglang:latest

以下以单张 GB300、BF16 权重为例启动服务。主模型和草稿模型均从本地目录加载：

export MODEL\_DIR="$PWD/RadixArk/DaisyRose-27B"

export DRAFT\_DIR="$PWD/RadixArk/Qwen3.8-27B-DSpark"

docker run --gpus '"device=0"' --ipc=host --shm-size 32g \

  -p 127.0.0.1:30000:30000 \

  --mount "type=bind,src=$MODEL\_DIR,dst=/model,readonly" \

  --mount "type=bind,src=$DRAFT\_DIR,dst=/draft,readonly" \

  lmsysorg/sglang:latest \

  python3 -m sglang.launch\_server \

  --model-path /model \

  --served-model-name DaisyRose-27B \

  --tp-size 1 --dp-size 1 \

  --context-length 262144 \

  --reasoning-parser qwen3 \

  --tool-call-parser qwen3\_coder \

  --trust-remote-code \

  --mem-fraction-static 0.85 \

  --kv-cache-dtype fp8\_e4m3 \

  --chunked-prefill-size 2048 \

  --mamba-full-memory-ratio 11.01 \

  --mamba-radix-cache-strategy extra\_buffer\_lazy \

  --mamba-ssm-dtype float32 \

  --speculative-algorithm DSPARK \

  --speculative-draft-model-path /draft \

  --speculative-draft-attention-backend flashinfer \

  --host 0.0.0.0 --port 30000

在 GB300 上使用 FP8 或 NVFP4 时，将 `MODEL_DIR` 改为对应下载目录即可。

### OpenAI 兼容 API 调用

安装客户端：

pip install openai

服务启动后，通过本地接口发起请求：

from openai import OpenAI

client = OpenAI(

    base\_url="<http://127.0.0.1:30000/v1>",

    api\_key="EMPTY",

)

sampling = {

    "temperature": 1.0,

    "top\_p": 0.95,

    "extra\_body": {

        "top\_k": 20,

        "min\_p": 0.0,

        "chat\_template\_kwargs": {"reasoning\_effort": "xhigh"},

    },

}

response = client.chat.completions.create(

    model="DaisyRose-27B",

    messages=[{"role": "user", "content": "360 有多少个正因数？"}],

    \*\*sampling,

)

print(response.choices[0].message.reasoning\_content)

print(response.choices[0].message.content)

点击阅读原文，即可跳转模型链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://modelscope.cn/organization/RadixArk?tab=model)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9090ac09&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247515905%26idx%3D1%26sn%3D6a4e1138f6cc2dd057e2a256614760ef)
