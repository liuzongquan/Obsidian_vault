---
title: "Wuli-Art 开源 MiniMax-H3-Turbo：4 步音视频生成背后的蒸馏与工程实现"
source: "魔搭ModelScope社区"
category: "综合"
score: 80
published: "2026-11-02T20:29:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515206&idx=1&sn=041e351380ff0692e1ee445e988db758"
tags: ["MiniMax-H3-Turbo", "音视频生成", "轨迹蒸馏"]
---

# Wuli-Art 开源 MiniMax-H3-Turbo：4 步音视频生成背后的蒸馏与工程实现

Wuli-Art开源MiniMax-H3-Turbo，用轨迹蒸馏、DMD与GAN实现4步联合音视频生成。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515206&idx=1&sn=041e351380ff0692e1ee445e988db758)

## 内容

魔搭ModelScope社区 2026-11-02 20:29 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=85833b29&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZQaUSWX1iaHjGa2jmjibfZBYajnzEBGib8GWSxLM48ojIOPZOR6T2o54KlrLAIYa03XXAcVnKu12icywKMGICgsX1MI72I0EQEw5Ac%2F0%3Fwx_fmt%3Djpeg)

Wuli-Art开源MiniMax-H3-Turbo模型，通过轨迹蒸馏、DMD和GAN技术实现4步极速音视频生成。

Wuli-Art 发布了基于 MiniMax-H3 的少步音视频生成模型 MiniMax-H3-Turbo，提供 4、6、8 步三个固定步数版本，支持文生音视频与首帧条件生成，配套工作流支持可选尾帧。模型采用轨迹蒸馏、DMD 和 GAN 相结合的技术方案，在减少去噪步骤的同时，针对运动连续性、条件遵循和音画事件对应进行优化。

音视频生成效果预览：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4624a708&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZRk4fPOrH9ia9FEM9ZhfuMloK9iasiaA1Sib5LmicUOGiaYof47zIZ7e4zokTZywcNQkMYXfPsferCSWZicW45LY6lRq1Vbe9u3ibib2pXs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

开源地址：

* 模型链接：  

  <https://www.modelscope.cn/models/Wuli-Art/MiniMax-H3-Turbo>
* 代码仓库：  

  <https://github.com/wuli-art/MiniMax-H3-Turbo-ComfyUI>
* 交互演示：  

  <https://cdn.wuli.art/image/minimax-h3-comparison-20261009-0ff4412f/index.html>

**01**

**联合音视频去噪，如何压缩到少步生成**

MiniMax-H3-Turbo 少步化的对象是联合音视频去噪过程，而不只是视频生成。MiniMax-H3 基座采用统一的多模态序列表示，由 H3-Omni-Transformer 联合预测视频与音频 latent，再通过各自的 VAE 解码。共享主干承担跨模态建模，模态差异主要体现在输入输出层及 AdaLN 等组件中。

在这样的系统里，一次去噪更新同时影响画面和声音的演化。步数减少后，每次更新需要跨越更大的噪声区间，既要建立画面结构和细节，也要维持跨帧运动与声音事件的对应。MiniMax-H3-Turbo 因此从采样轨迹、生成分布和感知质量三个层面提供训练约束。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=74241b89&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZQbj1a9gSqGbMhb7PblrUAZ29hB2nEm3zatSZJgh9KGvhhyWGzv8nE4WysZBI2KFc8QEibUWJD5oe1MQ4Yo7Bx5fAptMkdSNsLU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

轨迹蒸馏为学生提供跨噪声区间的状态更新监督。多步教师通过连续的小步更新，将噪声状态逐步推向数据分布；学生学习教师采样轨迹中的演化关系，使一次更新能够近似教师多次更新的作用。对于固定步数生成器，这种监督为有限更新次数内建立整体结构、条件信息和细节提供参照。

DMD（Distribution Matching Distillation，分布匹配蒸馏）则将约束推进到分布层面。它利用目标分布与学生生成分布的 score 估计差异，为生成器提供优化方向，使学生输出的整体分布接近目标分布。即便某条学生采样轨迹与教师并不完全重合，仍然可以从生成分布是否合理的角度获得训练信号。

轨迹监督与分布监督由此形成互补：前者关注不同噪声状态之间如何演化，后者约束学生最终生成的样本分布。两者分别为跨步更新和最终输出提供优化依据。

GAN 直接作用于学生生成器的输出。判别器以学生生成结果为判别对象，对抗损失通过生成结果反向传播，优化学生参数，为少步输出引入感知真实性约束，改善视频纹理细节，缓解少步蒸馏中可能出现的过度平滑。

三种训练信号分别对应状态更新、分布匹配和感知质量，共同服务于联合音视频的少步生成。

**02**

**少步生成效果，与原版 50 步同屏对比**

项目交互展示页收录了 9 组提示词、11 种配置、99 段视频，包含 Wuli-Art 的 4／6／8 步版本、原版 MiniMax-H3 的 50 步配置，以及其他加速方案，可用于对照不同配置下的生成表现。

4 步版本的多场景时序展示：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=08ca4366&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZQJCBvIiauIY39dfeg5qibpdBWDVAlCLpOweDfqHCRVSiaNN3rpIbuqBHiaTnV3ntV5yf5d92YwenfaW7m3ias0iboicLGOT69icIPKiauY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

项目展示页地址：

<https://cdn.wuli.art/image/minimax-h3-comparison-20261009-0ff4412f/index.html>

**03**

**本地部署与推理**

MiniMax-H3-Turbo 支持通过 Diffusers 脚本或 ComfyUI 进行本地音视频生成，需使用支持 CUDA 的 NVIDIA GPU。

### 环境安装

以下采用模型卡中 Ref2VA 验证过的 PyTorch 2.11.0、CUDA 13.0 和 Transformers 5.12.1 环境，需确保 NVIDIA 驱动兼容：

```
pip install torch==2.11.0 torchvision==0.26.0 \  
  --index-url https://download.pytorch.org/whl/cu130  
  
  
pip install "diffusers==0.40.0" "transformers==5.12.1" \  
  "huggingface_hub==1.27.0" accelerate peft safetensors av pillow  
  
  
pip install modelscope
```

### 模型下载

Turbo 权重需要配合原版 MiniMax-H3 的文本编码器、处理器和音视频 VAE 使用。以下从魔搭下载 8 步生成版本、8 步参考生成版本及所需基础组件，不下载原版 Transformer 和其他任务的重复权重。

```
modelscope download Wuli-Art/MiniMax-H3-Turbo \  
  --local-dir Wuli-Art/MiniMax-H3-Turbo \  
  --include "run_fl2va.py" "run_ref2va.py" \  
    "turbo-8step/*" "ref2va-turbo-8step/*"  
  
  
modelscope download MiniMax/MiniMax-H3 \  
  --local-dir MiniMax/MiniMax-H3 \  
  --include "model_index.json" "modular_model_index.json" \  
    "text_encoder/*" "tokenizer/*" "processor/*" \  
    "vae/*" "audio_vae/*" "scheduler/*" "audio_scheduler/*"  
  
  
TURBO_DIR="$PWD/Wuli-Art/MiniMax-H3-Turbo"  
BASE_DIR="$PWD/MiniMax/MiniMax-H3"
```

```
若仓库提示访问受限，需先使用具有访问权限的魔搭账号认证。后续命令在同一终端、执行下载命令的目录中运行。
```

### 文生音视频

使用 8 步版本生成视频及配套音频，提示词可同时描述画面、动作和声音：

```
python "$TURBO_DIR/run_fl2va.py" \  
  --model "$TURBO_DIR/turbo-8step" \  
  --components "$BASE_DIR" \  
  --steps 8 \  
  --prompt "A paper airplane glides through a bright classroom. Soft paper rustling and quiet classroom ambience." \  
  --height 768 --width 1344 \  
  --num-frames 124 --seed 42 \  
  --output t2va.mp4
```

```
输出为包含 H.264 视频和 AAC 音频的 MP4，帧率固定为 24 fps，不单独输出 WAV 文件。
```

### 首尾帧生音视频

通过 `--image` 指定首帧，使用 `--last-image` 进一步约束尾帧；仅提供首帧时，删除尾帧参数即可。

```
python "$TURBO_DIR/run_fl2va.py" \  
  --model "$TURBO_DIR/turbo-8step" \  
  --components "$BASE_DIR" \  
  --steps 8 \  
  --image first_frame.png \  
  --last-image last_frame.png \  
  --prompt "The scene in the first frame comes to life and transitions naturally to the final frame. Gentle wind and ambient outdoor sounds." \  
  --height 768 --width 1344 \  
  --num-frames 124 --seed 42 \  
  --output fl2va.mp4
```

```
--height  
 和 --width  
 必须同时设置，--seed  
 和 --num-frames  
 分别控制随机种子与生成帧数。
```

### 参考素材生音视频

Ref2VA 使用独立的 8 步权重及推理入口，可通过多个参考图像约束人物、服饰等内容：

```
python "$TURBO_DIR/run_ref2va.py" \  
  --model "$TURBO_DIR/ref2va-turbo-8step" \  
  --components "$BASE_DIR" \  
  --image person.png \  
  --image outfit.png \  
  --prompt "The person in the first reference wears the outfit in the second reference and walks naturally through a sunlit studio. Soft footsteps and quiet room ambience." \  
  --height 768 --width 1344 \  
  --num-frames 124 --seed 1 \  
  --output ref2va.mp4
```

```
参考输入也支持   
--video reference.mp4  
，可附加 --audio voice.wav  
 提供音频参考，但至少需要一张参考图像或一段参考视频。Ref2VA 默认开启 CPU 卸载，显存充足时可添加 --no-cpu-offload  
。
```

### 切换 4 步或 6 步版本

6 步版本使用独立 Transformer；4 步版本为适配器，还需下载原版Transformer：

```
modelscope download Wuli-Art/MiniMax-H3-Turbo \  
  --local-dir "$TURBO_DIR" \  
  --include "turbo-6step/*" "turbo-4step/*"  
  
  
# 仅使用 4 步版本时需要下载  
modelscope download MiniMax/MiniMax-H3 \  
  --local-dir "$BASE_DIR" \  
  --include "transformer/*"
```

```
使用 6 步版本时，将文生或首尾帧命令中的   
--model  
 改为 "$TURBO_DIR/turbo-6step"  
，并设置 --steps 6  
；4 步版本对应 "$TURBO_DIR/turbo-4step"  
 和 --steps 4  
。Ref2VA 保持固定 8 步，不使用上述切换方式。
```

```

```

```
点击阅读原文，即可跳转模型链接~
```

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://www.modelscope.cn/models/Wuli-Art/MiniMax-H3-Turbo)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9401355d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247515206%26idx%3D1%26sn%3D041e351380ff0692e1ee445e988db758)
