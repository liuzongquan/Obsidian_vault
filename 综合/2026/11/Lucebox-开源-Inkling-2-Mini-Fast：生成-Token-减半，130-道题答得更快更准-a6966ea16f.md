---
title: "Lucebox 开源 Inkling 2 Mini Fast：生成 Token 减半，130 道题答得更快更准"
source: "魔搭ModelScope社区"
category: "综合"
score: 82
published: "2026-11-26T16:56:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516134&idx=1&sn=ab1226e314f0577c390d2e2f556dfc9a"
tags: ["Inkling 2 Mini Fast", "GGUF量化", "ROCm"]
---

# Lucebox 开源 Inkling 2 Mini Fast：生成 Token 减半，130 道题答得更快更准

Lucebox 开源 Inkling 2 Mini Fast，生成 token 减少 50.2%，130 道题正确率从 83.8% 升至 87.7%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516134&idx=1&sn=ab1226e314f0577c390d2e2f556dfc9a)

## 内容

魔搭ModelScope社区 2026-11-26 16:56 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b32ec4fe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSm1xw9mib5ia2D6bUZISU0h5U3XaeyrxPJHAOI5YHNHicl0cj9RRjFXytKW31RSyW5HRicayvowicNJ96TH9KsWH746QLUQ5dL1y2Y%2F0%3Fwx_fmt%3Djpeg)

Lucebox开源Inkling 2 Mini Fast模型，通过权重调优与量化技术使生成Token减半、推理速度提升近一倍且准确率提高至87.7%，并提供针对AMD显卡优化的ROCm推理引擎支持。

### Lucebox 开源了**Inkling 2 Mini Fast**。这是基于 Thinking Machines Lab 的 Inkling 2 Mini 进行权重调优后推出的 GGUF 模型，提供动态 Q8、4/8 位混合量化和面向 16 GB 显卡的 4 位量化三种版本。 Lucebox 在单张 AMD Radeon AI PRO R9700 上对比了原版和 Fast 版。两版使用相同提示词和默认推理强度，在数学、Python 编程和多学科推理的 **130 道测试题**上，Fast 版的端到端总耗时接近减半，正确率从**83.8% 提升至 87.7%**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a94782a1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSicuawvAZRQjRA1wJibHBYDSfSuyG1gBNRv5kfQfmAtqZDnXssVdGCm9nYiaeMAPCE2frx3fHzv9P8H37SrL9zvMIMiaHY63AMgpc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**开源地址**

* ModelScope: 

  <https://modelscope.cn/models/Lucebox/Inkling-2-Mini-Fast-GGUF>

**01**

**权重调优与 GGUF 量化**

Inkling 2 Mini 采用循环式混合专家架构。每生成一个 token，模型中间的 **12 层要循环计算三次**，推理文本越长，累计计算也越多。Lucebox 通过调优模型权重，让 Fast 版在默认推理强度下用更少的 token 完成作答。  
团队使用 `luce_server` 在单张 R9700 上对比原版 `IQ4_NL` 和 Fast 混合量化版。两组均开启 DSpark，采样温度设为 0。评测选取 MATH-500 的 40 道数学题、HumanEval 的 40 道 Python 编程题和 MMLU-Pro 的 50 道多学科推理题。  
Fast 版的**总生成 token 数减少 50.2%**。其中，HumanEval 的推理 token 减少 **74%**，两版通过的题数相同。MATH-500 中因达到 token 上限而截断的回答从 5 条降至 0 条。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b5eaa65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZSPsaOLFm8A6ib7QD1wHEYicGWAMGqhcZicMYOQia6MJtcZqAhfYiaW7nrfTB0pALCib6PQIsCib58KXWdEsng8qicj7OiaGy0AW6E4qHwQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

三种 GGUF 版本的区别主要在于各模块采用的权重精度。

* **动态 Q8 版（21.3 GiB）**

  采用 `UD-Q8_K_XL`，精度在三个版本中最高。

* **4/8 位混合版（16.4 GiB）**

  将 MoE 专家权重量化为 `IQ4_NL`，注意力、模型尾部模块和输出头使用 `Q8_0`。上图中的 Fast 版采用这套配置。

* **4 位版（14.0 GiB**

  ）进一步对注意力、模型尾部模块和输出头使用 `IQ4_NL`，面向 16 GB 显卡。

**02**

**ROCm 推理引擎与单卡长上下文**

Lucebox 还测试了原版 Inkling 2 Mini 在其 ROCm 引擎上的吞吐。**预填充**是模型读入提示词、为后续生成准备状态的阶段。单张 R9700 处理 8K token 提示词时，预填充吞吐为 **3,628 tok/s**，到 32K 仍超过 3,300 tok/s。在 120K 提示词的同卡测试中，Lucebox 引擎达到 **2,456 tok/s**，`llama.cpp` 为 **202 tok/s**。  
**解码**是模型生成新 token 的阶段。DSpark 使用 `mtp.safetensors` 作为草稿模型，先提出候选 token，再由主模型验证。代码任务通过 HTTP 接口以 `temp=1.0` 采样时，单张 R9700 达到 **110.2 tok/s**。  
创意写作中候选 token 的接受率较低，单卡启用 DSpark 后，解码速度从 **79.8 提升至 80.8 tok/s**。原文报告的 **155.4 tok/s** 代码解码峰值来自双 GPU 测试。  
在长上下文测试中，Inkling 2 Mini 的混合滑动窗口注意力让 Lucebox 能把 **262K token 上下文**和 DSpark 草稿模型一同保留在单张 **32 GB R9700** 的显存中。在已有 262K 上下文的条件下，续写吞吐达到 **128.3 tok/s**。  
*左图为不同提示词长度下的预填充吞吐，右图为不同已有上下文长度下启用 DSpark 的续写吞吐：*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=753c1278&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZQSTXkF3BiazNGz4JdnHNj6ETA8hib97ticrxwgXw3Ts47QcNd4p2ZfBoD496EAwEhZqVscu3l5flChTeic2HXyMOPYBr3J1AI9zC4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**03**

**本地部署与推理**

Inkling 2 Mini Fast 提供三种 GGUF 权重，可用 Lucebox 或 llama.cpp 本地运行。

### 从魔搭下载权重

按需选择一种 GGUF。`IQ4_NL` 约 16.4 GiB，`IQ4_NL-16GB` 约 14.0 GiB，`UD-Q8_K_XL` 约 21.3 GiB。以下使用 `IQ4_NL`，并下载 Lucebox 用于 DSpark 投机解码的草稿权重 `mtp.safetensors`。  
仅使用 llama.cpp 时，可从下载命令中去掉 `mtp.safetensors`。

pip install -U modelscope

export MODEL\_DIR="$PWD/models/inkling2-fast"

export MODEL\_FILE="Inkling-2-Mini-Fast-IQ4\_NL.gguf"

modelscope download --model Lucebox/Inkling-2-Mini-Fast-GGUF \

  "$MODEL\_FILE" mtp.safetensors \

  --local-dir "$MODEL\_DIR"

### Lucebox 服务部署

安装 Git、CMake 和 ROCm 开发工具后，从源码构建 HIP 版 `luce_server`。将草稿权重与 GGUF 放在同一目录，服务启动时会自动识别。

git clone --recurse-submodules <https://github.com/Luce-Org/lucebox.git>

cd lucebox

cmake -S server -B server/build-hip -DCMAKE\_BUILD\_TYPE=Release \

  -DLUCE\_GPU\_BACKEND=hip -DLUCE\_HIP\_ARCHITECTURES=gfx1201

cmake --build server/build-hip --target luce\_server -j"$(nproc)"

./server/build-hip/luce\_server "$MODEL\_DIR/$MODEL\_FILE" \

  --target-device hip:0 --max-ctx 65536 --port 8080

### llama.cpp 服务部署

使用已包含 Inkling 2 Mini 支持的新版 llama.cpp。以下为 CPU 构建示例，直接加载本地 GGUF。

git clone <https://github.com/ggml-org/llama.cpp.git>

cd llama.cpp

cmake -S . -B build -DCMAKE\_BUILD\_TYPE=Release

cmake --build build --config Release --target llama-server -j

./build/bin/llama-server \

  --model "$MODEL\_DIR/$MODEL\_FILE" \

  --ctx-size 8192 --n-gpu-layers 0 \

  --host 127.0.0.1 --port 8080

### API 调用

两个服务使用同一端口，任选一个启动。服务就绪后，另开终端发送请求。

curl -sS <http://127.0.0.1:8080/v1/chat/completions> \

  -H 'Content-Type: application/json' \

  -d '{

    "model": "Inkling-2-Mini-Fast-IQ4\_NL.gguf",

    "messages": [{"role": "user", "content": "用 Python 实现一个 LRU 缓存。"}],

    "max\_tokens": 2048

  }'

点击阅读原文，即可跳转模型链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://modelscope.cn/models/Lucebox/Inkling-2-Mini-Fast-GGUF)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f43e12b1&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247516134%26idx%3D1%26sn%3Dab1226e314f0577c390d2e2f556dfc9a)
