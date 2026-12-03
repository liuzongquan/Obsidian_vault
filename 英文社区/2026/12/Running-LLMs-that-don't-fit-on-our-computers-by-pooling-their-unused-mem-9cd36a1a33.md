---
title: "Running LLMs that don't fit on our computers by pooling their unused memory"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-12-04T07:07:51+08:00"
link: "https://discuss.huggingface.co/t/running-llms-that-dont-fit-on-our-computers-by-pooling-their-unused-memory/193087"
tags: ["MeshKore", "分布式推理", "llama.cpp RPC"]
---

# Running LLMs that don't fit on our computers by pooling their unused memory

开发者发布 MeshKore，用 llama.cpp RPC 聚合多机闲置内存按层切分运行 125B 级开放权重模型。

[阅读原文](https://discuss.huggingface.co/t/running-llms-that-dont-fit-on-our-computers-by-pooling-their-unused-memory/193087)

## 内容

[![var_1796139937_9befv2](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/1/9/19bd537612ffeaadc500466e6f63519e5a1d806e_2_690x361.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/1/9/19bd537612ffeaadc500466e6f63519e5a1d806e.jpeg "var_1796139937_9befv2")

There are quite a few open-weight models I’d like to run and don’t have the memory for. The usual answers are a smaller quant or paying for an API, and I’d rather not depend on two or three companies for the big models. That bothered me enough to build MeshKore LLM.

We connect our computers, share some of the memory we’re not using, and together we run open-weight models that none of our machines could run alone. One model is split across the machines by layers, with llama.cpp RPC underneath. A hub measures what each machine can lend, assigns the layers and replans the cluster if a machine leaves. Which model depends on how much memory is lent. The biggest we’ve run so far is Qwen3.8-Flash-Next 125B-A6B at IQ3\_XXS, about 60 GB with KV cache and buffers, and the pool loads it whenever enough memory is lent.

**Anyone can join:**

* Install the node on your computer. It’s available for Apple silicon Macs with 16 GB or more. On Windows and Linux you build from source, I haven’t packaged those yet.
* Decide how much memory you want to share. It pauses on battery and stops when you say so.
* Earn credits by sharing memory and spend them to use the model from anywhere else. Using the network through your node’s local API is free. It’s OpenAI-compatible, on `http://127.0.0.1:17080/v1`, with a single model called `pool`.
* You don’t sign up for anything. The node makes its own keypair and that’s how the pool knows the machine.

It’s slower than running the same model on a single capable GPU, because every token waits on a round trip to each worker. And it isn’t private yet: the machines processing a request can read it while it runs, so don’t send sensitive information for now.

The network is already running, in public beta. The code is public at <https://github.com/asimovia/meshkore-llm> under the Sustainable Use License 1.0, which isn’t an open source license. I’ll add a link to the realtime monitor too in the comments.

What do you do with the models that don’t fit on your machine? I’d guess most of us drop to a smaller quant and live with it, but I don’t actually know.

2 posts - 1 participant

[Read full topic](https://discuss.huggingface.co/t/running-llms-that-dont-fit-on-our-computers-by-pooling-their-unused-memory/193087)
