---
title: "MiniMax-M3.1-Flash开源：428B 参数 / 23B 激活，推理速度提升近3倍！"
source: "魔搭ModelScope社区"
category: "综合"
score: 85
published: "2026-10-23T17:46:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247514909&idx=1&sn=d58600f61abd3ec5e583301d7688dae8"
tags: ["MiniMax M3.1 Flash", "428B参数", "推理快3倍"]
---

# MiniMax-M3.1-Flash开源：428B 参数 / 23B 激活，推理速度提升近3倍！

MiniMax开源M3.1 Flash权重，总参428B、激活23B，采用稀疏注意力与量化感知训练，线上推理速度提升近3倍、成本降70%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247514909&idx=1&sn=d58600f61abd3ec5e583301d7688dae8)

## 内容

魔搭ModelScope社区 2026-10-23 17:46 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=16023929&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSpX14S33b9uXEwsG6oyo1h7rmSA39L8N98WWMSsfhPia5ykqqdJmvFicibxSuiaCm7eRd59T3yjI3NhXXCSVMfztcOIwGdicgicib1Ec%2F0%3Fwx_fmt%3Djpeg)

MiniMax 正式开源 MiniMax M3.1 Flash 模型权重，总参数量 428B，激活参数量 23

### MiniMax 正式开源**MiniMax M3.1 Flash**模型权重，**总参数量 428B，激活参数量 23B。** Space Bunny 是 MiniMax M3.1 Flash 的早期版本。 相较 MiniMax M3，MiniMax M3.1 Flash 在智能体任务、编程、计算机操作及网络安全能力上进一步提升。技术上，MiniMax M3.1 Flash 将前三个全注意力层替换为稀疏注意力，采用量化感知训练降低专家计算和 KV 缓存精度，并通过功耗感知调度精细分配计算卡功耗。**线上推理速度提升近 3 倍，使用成本降低 70%。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc58c147&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSTWCwj85HPfl5Vt1urAFbmyFJiaLf7o48XfFPdgZ8TnDkPKIRzLLAfbib3rSpWwUufPELqso0U6Krg5bqM6o0X0wHUWsKGo5JJk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**开源地址：**

* 魔搭社区：

  <https://modelscope.cn/models/MiniMax/MiniMax-M3.1-Flash>
* 技术博客：

  <https://www.minimax.cn/blog/minimax-m31f>
* API 调用：

  <https://www.minimax.cn/>

**01**

**Agent、编程与 Computer Use 能力表现**

MiniMax M3.1 Flash 的能力提升集中在复杂 Agent 任务、软件工程、Computer Use 和网络安全四类场景，重点从“理解任务”推进到“调用工具、连续操作并完成交付”。  
完整评测结果如下：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f48f8196&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZTs8M8CQVCAsvsdgsMqXsr4ECgRBg6lRLcIhl8ZP91LLtJRKjvLhlfyzYTdc1ibV85eLgZgakn17icwjbt8drpzY8XBib5TITlrMM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

### 复杂任务与自动化

MiniMax M3.1 Flash 在 AutomationBench 和 BankerToolBench 中表现突出。前者由跨 SaaS 系统的真实企业任务组成，覆盖销售、营销、运营、客服、财务和人力资源等工作流；后者重点考察多步骤规划、跨文档与跨文件一致性、金融合规以及工具链式调用。

### 编程与软件工程

DeepSWE 要求模型独立完成代码理解、功能开发、问题修复和测试验证，重点考察贯穿完整开发流程的长链路执行能力。MiniMax M3.1 Flash 在 DeepSWE v1.1 中达到顶尖模型水平，在自然语言到代码仓库操作和代码重构任务中也取得了稳定表现。

### Computer Use

OSWorld 2.0 衡量跨应用电脑操作能力，Agents’ Last Exam（ALE）则聚焦真实且具有经济价值的专业任务。按照 MiniMax 公布的对比结果，MiniMax M3.1 Flash 在两项评测中均位列国产模型第一，体现了真实环境交互、工具使用和连续任务执行能力。

### 网络安全

MiniMax M3.1 Flash 在 CyberGym 中表现突出，覆盖漏洞发现与验证任务。据 MiniMax 内部安全专家评测，MiniMax M3.1 Flash 还可用于代码审计、漏洞修补、渗透测试、恶意代码分析和逆向工程；这部分场景表现来自内部评测，与公开基准结果分开看待。  
在推理效率方面，MiniMax 通过更激进的稀疏化策略提升了 MiniMax M3.1 Flash 的输出速度。官方 Blog 未进一步披露具体注意力结构；日常使用场景下，输出速度可达 200+ TPS，中位数（P50）稳定达到 170+ TPS。

**02**

**Agent 任务的性能与成本**

在 Automation-Bench、DeepSWE 和 Agents’ Last Exam 三项评测中，MiniMax M3.1 Flash 都处在**较靠前的性能—成本区间：以较低的任务开销，获得接近高分模型的任务表现。** 这里比较的是完成整项任务的实际开销。  
在 Automation-Bench 中，MiniMax M3.1 Flash 从 low 到 max 的不同推理配置形成了连续的性能—成本曲线；随着推理强度提高，任务得分持续提升，单任务成本仍保持在较低区间：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a5ac3e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQx840SWlWibuib46DJYMemp7pfu7L79pwulFE2gCRbdbVsmSJ7cnUv6QGhpMvQaWvZTjNBD7CkWHvPicRh1eA73plXM9pGfBXVfk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

在 DeepSWE v1.1 中，MiniMax M3.1 Flash 的不同配置覆盖从低成本到高性能的多个档位。最高配置进入高分模型区间，同时维持较低的单任务开销：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c307885&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZRCzZkSXXfA6jWXhLqKBPq1tGdgTw0V9icfVe4nN7VqcUwn0A0EaqrUJKDlE2BwQOG7BTtFESnaRWD12T7pM11RicGM2IWyST2ick%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在 DeepSWE v1.1 中，MiniMax M3.1 Flash 的不同配置覆盖从低成本到高性能的多个档位。最高配置进入高分模型区间，同时维持较低的单任务开销：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=951bb4a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZSykzSvVSicXR7DyGTicA240gFV6qBhb4NIZCVcACmlPbsgfUysicesZhvwZGAib0QBXVuCjRM0qq2GrRp7l3zA1sgPYpWOyVCNiaKI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**03**

**本地部署与推理**

MiniMax M3.1 Flash 支持通过 SGLang、vLLM 部署推理服务，需要 Linux 多 GPU 服务器。以下采用官方单节点 4 张 B300 的部署配置，通过 Docker 启动，需提前安装 NVIDIA Container Toolkit。

### 模型下载

pip install modelscope

modelscope download --model MiniMax/MiniMax-M3.1-Flash \

  --local\_dir MiniMax/MiniMax-M3.1-Flash

### SGLang 部署

在执行模型下载命令的目录中，启动官方镜像并挂载模型：

docker pull lmsysorg/sglang:dev-minimax-m31-flash

docker run -it --gpus all --ipc=host --network=host \

  --volume "$PWD/MiniMax:/models:ro" \

  --entrypoint /bin/bash \

  lmsysorg/sglang:dev-minimax-m31-flash

在容器内启动服务：

FMHA\_SM100\_ALLOW\_JIT=1 \

sglang serve \

  --trust-remote-code \

  --model-path /models/MiniMax-M3.1-Flash \

  --served-model-name minimax-m31-flash \

  --reasoning-parser minimax-m3 \

  --tool-call-parser minimax-m3 \

  --tp 4 \

  --moe-runner-backend flashinfer\_trtllm\_routed \

  --speculative-algorithm DSPARK \

  --speculative-use-block-verification \

  --cuda-graph-backend-prefill breakable \

  --chunked-prefill-size 32768 \

  --max-running-requests 128 \

  --cuda-graph-max-bs-decode 128 \

  --mem-fraction-static 0.8 \

  --tokenizer-worker-num 8 \

  --host 0.0.0.0 --port 30000

### vLLM 部署

在执行模型下载命令的目录中，启动官方镜像并挂载模型：

docker pull vllm/vllm-openai:minimax-m31-flash

docker run -it --gpus all --ipc=host --network=host \

  --volume "$PWD/MiniMax:/models:ro" \

  --entrypoint /bin/bash \

  vllm/vllm-openai:minimax-m31-flash

在容器内启动服务：

VLLM\_FLOAT32\_MATMUL\_PRECISION=high \

vllm serve /models/MiniMax-M3.1-Flash \

  --served-model-name minimax-m31-flash \

  --tensor-parallel-size 4 \

  --reasoning-parser minimax\_m3 \

  --enable-auto-tool-choice \

  --tool-call-parser minimax\_m3 \

  --block-size 128 \

  --kv-cache-dtype nvfp4 \

  --attention-config \

    '{"indexer\_kv\_dtype":"nvfp4","use\_prefill\_query\_quantization":true}' \

  --compilation-config \

    '{"cudagraph\_mode":"FULL\_AND\_PIECEWISE"}' \

  --speculative-config \ 

    '{"method":"dspark","num\_speculative\_tokens":3,"attention\_backend":"FLASH\_ATTN","kv\_cache\_dtype":"fp8","draft\_sample\_method":"probabilistic","rejection\_sample\_method":"block"}' \

  --max-num-seqs 256 \

  --disable-hybrid-kv-cache-manager \

  --host 0.0.0.0 --port 8000

### 调用本地服务

通过 OpenAI 兼容接口调用。以下调用 vLLM，使用 SGLang 时将端口改为 30000：

curl -N <http://127.0.0.1:8000/v1/chat/completions> \

  -H "Content-Type: application/json" \

  -d '{

    "model": "minimax-m31-flash",

    "messages": [

      {"role": "user", "content": "请介绍一下稀疏注意力的工作原理。"}

    ],

    "temperature": 1.0,

    "top\_p": 0.95,

    "max\_tokens": 4096,

    "stream": true

  }'

点击阅读原文，即可跳转链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://modelscope.cn/models/MiniMax/MiniMax-M3.1-Flash)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c7e37e34&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247514909%26idx%3D1%26sn%3Dd58600f61abd3ec5e583301d7688dae8)
