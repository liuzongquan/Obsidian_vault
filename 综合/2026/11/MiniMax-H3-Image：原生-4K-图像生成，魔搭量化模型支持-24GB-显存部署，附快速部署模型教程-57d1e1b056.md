---
title: "MiniMax-H3-Image：原生 4K 图像生成，魔搭量化模型支持 24GB 显存部署，附快速部署模型教程"
source: "魔搭ModelScope社区"
category: "综合"
score: 86
published: "2026-11-12T11:40:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515693&idx=1&sn=462294c92590debbde2a43e96d7827f5"
tags: ["MiniMax-H3-Image", "原生4K", "24GB显存"]
---

# MiniMax-H3-Image：原生 4K 图像生成，魔搭量化模型支持 24GB 显存部署，附快速部署模型教程

MiniMax 开源 H3-Image 统一文生图、参考图生成与图像编辑，原生4096×4096，剪枝量化后可24GB显存部署。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515693&idx=1&sn=462294c92590debbde2a43e96d7827f5)

## 内容

魔搭ModelScope社区 2026-11-12 11:40 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=06e40721&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZSniaqLV1cp1eLfbojEn2O2ckIbibaSCBetlIkx9CI079fCbrltSOgam2ujic1zXBbL2oVLL7UicENtRWckKK3fL1DPpiciaicRAKQ4uQ%2F0%3Fwx_fmt%3Djpeg)

MiniMax开源MiniMax-H3-Image模型，统一文生图、参考图生成和图像编辑能力，支持原生4096×4096像素输出，通过剪枝量化可在24GB显存本地部署。

![image.png](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4e315f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQPictx5gzSLPMVCibuulmTHyh0nTGE35ppcshIyVtDSFzJecBhtVL7ia8DmDKRRZJiaSzCCwhiaYEnLib1NibzichSziaNln23oREJcOS8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

MiniMax 正式开源 **MiniMax-H3-Image**，基于 H3 将**文生图、参考图生成和图像编辑**统一在一个模型中。模型经过 6 步蒸馏，可**直接生成 4096 × 4096 像素、约 16 MP 的图像**，无需超分辨率放大，并支持多种宽高比及最多 16 张参考图像。  
针对本地部署，DiffSynth-Studio 与 EntroPack **提供剪枝和量化**推理方案，**剪枝可减少约 39% 的模型参数**。结合平均 3bit 混合量化，**模型可在 24GB 显存 + 8GB 内存的配置下运行**，无需 Offload，同时提供 ComfyUI 工作流及面向多 GPU 服务器的 SGLang Diffusion 部署方案。

![image](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ac79e3f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSTX8qaAVPR7E6xuP7neErSILdy0JUkzgeP1scRHB9BibU6RjdcCE5sia7qD2GsXzFCZWwEVn5aXGwZ7Ut5xKKsdF4y7MR7No6Mw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

此次还同步开源提示词改写模型 MiniMax-H3-Image-PE，可将简短请求扩展为详细的图像描述，并给出宽高比建议。  
**开源地址：**

* 模型权重：

  <https://modelscope.cn/models/MiniMax/MiniMax-H3-Image>
* 提示词改写（PE）：

  <https://modelscope.cn/models/MiniMax/MiniMax-H3-Image-PE>
* 剪枝与量化模型：

  <https://modelscope.cn/models/DiffSynth-Studio/MiniMax-H3-Image-EntroPack>

**01**

**模型生成效果**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c730e45&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZSwIgOu9YaBsAibLw3o5rWibwvJH3uibUXTI1Eevicc7Wia0JrqSjQ7W39gSLYibpUsUcXlcIhYcjvw1mLE1icjV9hssL9N3ro3zRnUJQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

写实摄影风格

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3be7dbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSJzyrlrFWZPgNGPWtGtpuTv3aFPXBgXiaKDjiaTwUiadlLrGjy5WGKVo6ChhpLSzMgrmg60QSBkfI8GNv67DCjibicJJQouuIu5vZE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

超现实主义时尚摄影

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=92ffc525&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZTXMmzZbCT4wjlXGoibsSNLRpYj9WJGMF0tzjvZFr035sWRjRsS8OxT6wEOe5r4NZ8icAEkzfwgxDtyoBiaAeEA86ERRyncW4gfrM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

环境概念设计

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0dd49e7f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZTpfEtvlTGwfXNHSmhlJE6ollx6QqeVPmZl67YBS9t5mb1M32lQ6sEuZ47RaGWOyddohLQ2km0MNmks8ndSjcKkTun2ca6jpOI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

角色、生物与道具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8fda7ca6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSOtlVpUibBHWPIpsdZ703EtgJI4hyJPru187vrdqYuaYibMU01rGps11SkQ9o6O3PnUfMBR08MoLgzpywKYo23QAgYjwyhEAU3M%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

绘画与插画风格

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=02d26bf3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZQrSPmyCHCDZmiaO5mxJnowIoNbA6IbQC7e5CfB9q9hN8ASTLianCOc1eQHkKtxFToP3JL4wcgQW2u5oNOdDaCacJMocd4WIzXBI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

带推理能力的文本渲染：中英文逻辑谜题，在图板上正确解答

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=433099c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZR8aP0bjcjK56t1ccnk4ZNbicr6NdJvmJwW5LQiaPeehyEuJic7TVic0T1FbQbIaYYSMjXXEZmKobEKg0H8nBwu1xn6ONkNrh6ibOQg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图像编辑，单参考图：无纹理 3D 渲染图（左）转化为月球研究基地的电影剧照（右）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73f0b433&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZTOUGLib3q6UX3Oicg2xc9ppupIUbiaibHiaKbQibzaBfq1teb7DQFbib4FnStE8g0Viac7DYrVqFCOpVHh2ZLlOyQyXl8UubW7JKjsQkE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图像编辑，单参考图：一张游戏地图（左）转换为从红色箭头位置出发的第一人称3D游戏视角，并将地图作为小地图显示（右）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=af85a912&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZTbuv7HficeylGD3pFuD5mxDGDl33ZWWk499KiaANElX5T8ibHWdUt6lsReIXPib6xoMsoB2J0wS8KsHtdHlwRvxx1A2Jcu8DlV2zM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图像编辑，十张参考图：一间空房间和九件家具（上）组合成一个完整的客厅（下）

**02**

**模型剪枝**

在本次 MiniMax 开源的 MiniMax-H3-Image 模型中，模型经过了步数蒸馏，因此模型只需在固定的 6 个 sigma 参数处推理，但模型中仍存在冗余的参数以兼容其他 sigma 数值。  
为减少资源占用，可对这部分冗余参数进行剪枝，目前有两种剪枝方案：

* <https://modelscope.cn/models/Comfy-Org/MiniMax-H3-Image>：对冗余的部分进行 SVD 低秩矩阵分解，可在 ComfyUI 中使用，有误差
* <https://modelscope.cn/models/DiffSynth-Studio/MiniMax-H3-Image-EntroPack>：对 sigma 参数的推理中间产物做缓存，替代冗余部分的计算，可在 DiffSynth 中使用，无误差

两种剪枝方案都可以减少约 39% 的参数。

![image.png](https://wechat2rss.bestblogs.dev/img-proxy/?k=91c1e7b5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTerEEibuh8cLdLRRY3pAVVCfQTfdw4iaVicYNwprvHO6YvbcukevkNGibEX3JELGlvxe0icxG2GSIgvrb5MMIFQMTZ1xRsX9iaAwnLM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**03**

**本地推理**

MiniMax-H3-Image 的模型参数量非常大，针对不同的硬件条件，我们提供了多种推理方案。

### 消费级 NVIDIA GPU RTX 4090

以 RTX 4090 为例，GPU 显存只有 24G，因此需要对模型进行量化压缩，我们推荐使用 DiffSynth + EntroPack 进行推理。  
安装 Python 环境：

pip install diffsynth==2.2.2

pip install cupy-cuda12x # or cupy-cuda13x

方案一：24GB 显存 + 32GB 内存，开启 INT8 量化 + ConvRot 提升精度，DiT 部分开启动态 CPU Offload，Text Encoder 部分开启 Disk Offload 流式加载和推理，**图像生成质量几乎无损。**

import torch

from diffsynth.pipelines.minimax\_h3\_image import MiniMaxH3ImagePipeline, ModelConfig

quant\_vram\_config = {

    "offload\_dtype": torch.bfloat16,

    "offload\_device": "cpu",

    "onload\_dtype": torch.bfloat16,

    "onload\_device": "cpu",

    "preparing\_dtype": torch.bfloat16,

    "preparing\_device": "cuda",

    "computation\_dtype": torch.bfloat16,

    "computation\_device": "cuda",

}

offload\_vram\_config = {

    # 如果有更多内存，可以设置 offload\_vram\_config = quant\_vram\_config

    "offload\_dtype": "disk",

    "offload\_device": "disk",

    "onload\_dtype": "disk",

    "onload\_device": "disk",

    "preparing\_dtype": torch.bfloat16,

    "preparing\_device": "cuda",

    "computation\_dtype": torch.bfloat16,

    "computation\_device": "cuda",

}

pipe = MiniMaxH3ImagePipeline.from\_pretrained(

    torch\_dtype=torch.bfloat16,

    device="cuda",

    model\_configs=[

        ModelConfig(

            model\_id="DiffSynth-Studio/MiniMax-H3-Image-EntroPack",

            origin\_file\_pattern="models/dit\_8bit\_int8.safetensors",

            origin\_config\_file="models/dit\_8bit\_int8.json",

            \*\*quant\_vram\_config,

        ),

        ModelConfig(

            model\_id="DiffSynth-Studio/EntroPackPreQuants",

            origin\_file\_pattern="models/MiniMax-H3/text\_encoder\_int8\_convrot.safetensors",

            origin\_config\_file="models/MiniMax-H3/text\_encoder\_int8\_convrot.json",

            \*\*offload\_vram\_config,

        ),

        ModelConfig(

            model\_id="MiniMax/MiniMax-H3-Image",

            origin\_file\_pattern="pdd\_fused\_heads.safetensors",

            \*\*quant\_vram\_config,

        ),

        ModelConfig(

            model\_id="DiffSynth-Studio/MiniMax-H3-Image-EntroPack",

            origin\_file\_pattern="models/vae\_int8.safetensors",

            \*\*quant\_vram\_config,

        ),

    ],

    processor\_config=ModelConfig(model\_id="MiniMax/MiniMax-H3-Image", origin\_file\_pattern="processor/"),

    # 将 vram\_limit 设置为显存上限（GB），可以在更小显存的 GPU 上运行

    vram\_limit=20,

)

prompt = "A cat is sitting on the table. A book is on the table."

image = pipe(prompt=prompt, height=4096, width=4096, seed=42)

image.save("MiniMax-H3-Image-Pruned-EntroPack.jpg")

方案二：24GB 显存 + 8GB 内存，以 8.5bit 、5bit 和 2.9 bit 混合量化到 3bit 的平均精度，无任何 Offload，**生成大量图片时速度最快。**

import torch

from diffsynth.pipelines.minimax\_h3\_image import MiniMaxH3ImagePipeline, ModelConfig

pipe = MiniMaxH3ImagePipeline.from\_pretrained(

    torch\_dtype=torch.bfloat16,

    device="cuda",

    model\_configs=[

        ModelConfig(

            model\_id="DiffSynth-Studio/MiniMax-H3-Image-EntroPack",

            origin\_file\_pattern="models/dit\_extreme\_3bpp.safetensors",

            origin\_config\_file="models/dit\_extreme\_3bpp.json",

        ),

        ModelConfig(

            model\_id="DiffSynth-Studio/EntroPackPreQuants",

            origin\_file\_pattern="models/MiniMax-H3/text\_encoder\_3bpp.safetensors",

            origin\_config\_file="models/MiniMax-H3/text\_encoder\_3bpp.json",

        ),

        ModelConfig(

            model\_id="MiniMax/MiniMax-H3-Image",

            origin\_file\_pattern="pdd\_fused\_heads.safetensors",

        ),

        ModelConfig(

            model\_id="DiffSynth-Studio/MiniMax-H3-Image-EntroPack",

            origin\_file\_pattern="models/vae\_int8.safetensors",

        ),

    ],

    processor\_config=ModelConfig(model\_id="MiniMax/MiniMax-H3-Image", origin\_file\_pattern="processor/"),

)

prompt = "A cat is sitting on the table. A book is on the table."

image = pipe(prompt=prompt, height=4096, width=4096, seed=42)

image.save("MiniMax-H3-Image-Pruned-EntroPack.jpg")

我们也提供了 ComfyUI 工作流：<https://modelscope.cn/models/DiffSynth-Studio/MiniMax-H3-Image-EntroPack/tree/master/comfyui>

### NVIDIA GPU H20

H20 是目前广泛用于数据中心服务器上的低成本推理 GPU，使用 DiffSynth + EntroPack，首先使用 DiffSynth 中的自定义注意力算子，启用 Sage Attention 中量化后的注意力算子（以下代码需要在 import diffsynth 之前执行）。

import os

os.environ["DIFFSYNTH\_ATTENTION\_IMPLEMENTATION"] = "sage\_attention\_h20\_fast"

from sageattention import sageattn\_qk\_int8\_pv\_fp8\_cuda\_sm90

from diffsynth.core.attention.common import rearrange\_out, rearrange\_qkv

from diffsynth.core.attention.registry import register\_attention\_implementation

def sage\_attention\_h20\_fast(q, k, v, q\_pattern="b n s d", k\_pattern="b n s d", v\_pattern="b n s d", out\_pattern="b n s d", dims=None, scale=None):

    required\_in\_pattern, required\_out\_pattern = "b s n d", "b s n d"

    q, k, v = rearrange\_qkv(q, k, v, q\_pattern, k\_pattern, v\_pattern, required\_in\_pattern, dims)

    q, k, v = q.contiguous(), k.contiguous(), v.contiguous()

    out = sageattn\_qk\_int8\_pv\_fp8\_cuda\_sm90(

        q, k, v,

        tensor\_layout="NHD",

        qk\_quant\_gran="per\_warp",

        pv\_accum\_dtype="fp32+fp32",

        smooth\_k=False,

        is\_causal=False,

        sm\_scale=scale,

    )

    out = rearrange\_out(out, out\_pattern, required\_out\_pattern, dims)

    return out

register\_attention\_implementation(

    "sage\_attention\_h20\_fast",

    sage\_attention\_h20\_fast,

    supports\_causal=False,

    supports\_window=False,

    supports\_mask=False,

)

启用 INT8 量化 + ConvRot 提升精度 + 编译加速，开始模型推理：

import torch

from diffsynth.pipelines.minimax\_h3\_image import MiniMaxH3ImagePipeline, ModelConfig

pipe = MiniMaxH3ImagePipeline.from\_pretrained(

    torch\_dtype=torch.bfloat16,

    device="cuda",

    model\_configs=[

        ModelConfig(

            model\_id="DiffSynth-Studio/MiniMax-H3-Image-EntroPack",

            origin\_file\_pattern="models/dit\_8bit\_int8.safetensors",

            origin\_config\_file="models/dit\_8bit\_int8.json",

        ),

        ModelConfig(

            model\_id="DiffSynth-Studio/EntroPackPreQuants",

            origin\_file\_pattern="models/MiniMax-H3/text\_encoder\_int8\_convrot.safetensors",

            origin\_config\_file="models/MiniMax-H3/text\_encoder\_int8\_convrot.json",

        ),

        ModelConfig(

            model\_id="MiniMax/MiniMax-H3-Image",

            origin\_file\_pattern="pdd\_fused\_heads.safetensors",

        ),

        ModelConfig(

            model\_id="DiffSynth-Studio/MiniMax-H3-Image-EntroPack",

            origin\_file\_pattern="models/vae\_int8.safetensors",

        ),

    ],

    processor\_config=ModelConfig(model\_id="MiniMax/MiniMax-H3-Image", origin\_file\_pattern="processor/"),

)

pipe.compile\_pipeline()

prompt = "A cat is sitting on the table. A book is on the table."

image = pipe(prompt=prompt, height=4096, width=4096, seed=42)

image.save("MiniMax-H3-Image-Pruned-EntroPack.jpg")

**首次推理有减速效果**，其后每次推理都会加速，适合用于部署线上推理服务，用于处理大批用户请求。

* 在 4096 分辨率下，需要约 50GB 显存，生成一张图需要 39s，推理速度比 ComfyUI 快 18%
* 在 2048 分辨率下，需要约 48GB 显存，生成一张图需要 9.4s，推理速度比 ComfyUI 快 8%

更多基于 DiffSynth 的推理和训练方案，请参考：<https://diffsynth-studio-doc.readthedocs.io/zh-cn/latest/Model_Details/MiniMax-H3-Image.html>

### 多 GPU 服务器上的推理服务部署

对于多 GPU 服务器，我们推荐使用 SGLang、vLLM-Omni 等框架部署模型推理服务，下面以 SGLang Diffusion 为例，分别演示文生图和参考图编辑。  
部署模型推理服务：

# 安装环境

git clone <https://github.com/sgl-project/sglang.git> sglang-h3-image

git -C sglang-h3-image checkout \

  eef6d87111ca94083f2840821de02d037463c174

python3.12 -m venv sglang-h3-image/.venv

source sglang-h3-image/.venv/bin/activate

python -m pip install --upgrade pip

python -m pip install --pre -e "./sglang-h3-image/python[diffusion]"

pip install modelscope requests

# 下载模型

modelscope download MiniMax/MiniMax-H3-Image \

  --local-dir MiniMax/MiniMax-H3-Image

modelscope download MiniMax/MiniMax-H3 \

  --local-dir MiniMax/MiniMax-H3 \

  --include "text\_encoder/\*"

export MODEL\_DIR="$PWD/MiniMax/MiniMax-H3-Image"

export TEXT\_ENCODER\_DIR="$PWD/MiniMax/MiniMax-H3/text\_encoder"

# 启动推理服务

sglang serve \

  --model-path "$MODEL\_DIR" \

  --text-encoder-path "$TEXT\_ENCODER\_DIR" \

  --host 127.0.0.1 \

  --port 30000 \

  --warmup-mode off

发起图像生成请求：

import base64

from pathlib import Path

import requests

# 文生图

response = requests.post(

    "<http://127.0.0.1:30000/v1/images/generations>",

    json={

        "prompt": (

            "A cinematic photograph of a red fox in a misty forest "

            "at dawn. Soft golden sunlight passes through tall pine "

            "trees, delicate dew on foliage, detailed natural fur, "

            "shallow depth of field, no text."

        ),

        "size": "4096x4096",

        "num\_inference\_steps": 6,

        "guidance\_scale": 1,

        "seed": 42,

        "generator\_device": "cpu",

        "response\_format": "b64\_json",

    },

    timeout=1800,

)

response.raise\_for\_status()

image = base64.b64decode(response.json()["data"][0]["b64\_json"])

Path("output.png").write\_bytes(image)

# 图像编辑

response = requests.post(

    "<http://127.0.0.1:30000/v1/images/edits>",

    files={"image": ("reference.png", open("reference.png", "rb"), "image/png")},

    data={

        "prompt": (

            "Transform <Picture 1> into a cinematic watercolor "

            "illustration. Preserve the subject identity, pose "

            "and overall composition. Use soft paper texture "

            "and warm natural lighting."

        ),

        "size": "4096x4096",

        "num\_inference\_steps": "6",

        "guidance\_scale": "1",

        "seed": "42",

        "generator\_device": "cpu",

        "response\_format": "b64\_json",

    },

    timeout=1800,

)

response.raise\_for\_status()

image = base64.b64decode(response.json()["data"][0]["b64\_json"])

Path("edited.png").write\_bytes(image)

点击阅读原文，即可跳转模型链接~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://modelscope.cn/models/MiniMax/MiniMax-H3-Image)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4833743d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247515693%26idx%3D1%26sn%3D462294c92590debbde2a43e96d7827f5)
