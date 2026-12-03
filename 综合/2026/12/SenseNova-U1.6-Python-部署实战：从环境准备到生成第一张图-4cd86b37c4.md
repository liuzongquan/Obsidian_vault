---
title: "SenseNova U1.6 Python 部署实战：从环境准备到生成第一张图"
source: "掘金本周最热"
category: "综合"
score: 72
published: "2026-12-02T18:37:23+08:00"
link: "https://juejin.cn/post/7714541774019067930"
tags: ["SenseNova U1.6", "Python部署", "文生图"]
---

# SenseNova U1.6 Python 部署实战：从环境准备到生成第一张图

实操教程记录SenseNova U1.6从GPU预检、ModelScope权重下载到生成2048×2048图片的完整部署流程。

[阅读原文](https://juejin.cn/post/7714541774019067930)

## 内容

之前我把 SenseNova U1.5 亲自部署到服务器上跑过一遍，网络和依赖都留下了一些经验。 SenseNova U1.6 上线后，我先把 Python 推理这条路线单独重新跑通：从检查显卡、准备环境和下载权重开始，到最后确认输出图片能打开。

实际执行的时候，大概是这样一个流程：：

0. 确认容器能看到 GPU，并把工作目录放在数据盘。
1. 用 SenseNova-U1 仓库和 uv 建立独立 Python 环境。
2. 网络不通时换到 ModelScope，等完整快照落盘。
3. 运行 t2i 示例，检查退出码、输出文件和 GPU 采样。

| 本次 Python 部署项 | 实际记录 |
| --- | --- |
| 系统预检 | Python 3.12.3、PyTorch 2.8.0+cu128、nvidia-smi 显示 CUDA Version 13.0 |
| 项目环境 | Python 3.11.18、PyTorch 2.8.0+cu128、CUDA build 12.8 |
| 模型快照 | ModelScope，20 个文件，约 44 分钟 |
| 首次出图 | 2048×2048，退出码 0，约 98 秒 |

这次 Python 环境是 **Python 3.11.18、PyTorch 2.8.0+cu128**，权重通过 ModelScope 下载完成。模型生成了一张 2048×2048 图片，推理进程返回 python\_exit=0，耗时约 98 秒。中途遇到的 Hugging Face 网络不可达和虚拟环境缺少 pip 模块，也都在对应步骤里处理了。ComfyUI 是另一条入口，这篇先把命令行推理讲清楚。

## 一、先看服务器规格和数据盘

### 1. 页面上的 GPU 规格，和容器里看到的设备分开记

我在 AutoDL 创建实例时选的是页面标注的 **vGPU-48GB**，页面同时列出 25 核 CPU、90GB 内存、30GB 系统盘和扩容后的 100GB 数据盘。平台规格页说明租到的配置；实际运行设备和挂载路径还得登录后检查。

![AutoDL 实例的 vGPU、CPU 和磁盘规格](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/a442213f7e374f1699203e10d36b6533~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=2zUqXyazsZTkAwkkl6lXjmt3sfg%3D)

平台创建页先确定租用档位；登录容器后，我再用终端核实运行时设备和磁盘挂载。实际环境报告的 GPU 名称是 NVIDIA GeForce RTX 4090，/root/autodl-tmp 挂载了 100GB 数据盘。我把模型、缓存和生成结果都放在这里，系统盘只有 30GB；平台标注的 vGPU-48GB 则保留为资源档位，不和容器返回的设备名称混写。

平台显示的是租用时选择的规格，容器名称来自启动后的运行信息；后面排查显存和 CUDA 时，我会以实际执行命令返回的结果为准。 运行设备和挂载点都以容器内的检查结果为准。

![容器中的 GPU 名称和数据盘挂载情况](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/b69c3d3bd21241f49c915afe91d2bff0~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=Mv0RrPmQjcTldm5haezw6ObhXqU%3D)

数据盘检查之后，我才确定模型、uv 缓存和生成结果都放到 /root/autodl-tmp。系统盘空间更小，仓库本身不大，但模型分片和下载缓存加起来会占不少空间。U16\_ROOT 只是当前 shell 的环境变量，新开终端时不会自动继承；后面监控命令报 /logs 不存在，就是因为我当时忘了重新 export。

### 2. 建立工作目录，后面命令都用同一个根路径

先把项目、模型、输出、日志和缓存目录建在数据盘。下面的 U16\_ROOT 是后续命令共用的路径；如果你的挂载点不同，只改这一行。

```
export U16_ROOT=/root/autodl-tmp/sensenova-u16
mkdir -p "$U16_ROOT"/{repo,models,outputs,logs,workflows,cache}
export HF_HOME="$U16_ROOT/cache/huggingface"
export UV_CACHE_DIR="$U16_ROOT/cache/uv"
```

我有一次在新终端里直接启动 GPU 监控，忘记重新 export U16\_ROOT，输出路径就变成了 /logs/python-gpu-monitor.csv。**每开一个新终端，都要重新设置 U16\_ROOT**；这几行可以先放在终端记录里，换窗口时重新执行。

![设置 U16_ROOT 并创建模型、日志和输出目录](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/571cae17728840249986592f81fce3b1~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=fDqF46OpH7elcnm%2Fomt8whfafyQ%3D)

这一步只建立目录和环境变量，还没有安装 Python 包，也没有测试 GPU。模型下载、推理输出和运行日志分别落在 models、outputs、logs 下，后面查错时可以从日志定位当时执行的命令。接下来我用 df 看挂载容量、用 nvidia-smi 看设备，再让当前 Python 导入 torch，避免把路径准备误当成环境已经就绪。

### 3. 下载权重前先确认 GPU、CUDA 和数据盘

模型还没下载时，我先检查挂载点和 PyTorch 能不能访问 CUDA：

```
df -hT /root/autodl-tmp
nvidia-smi
python3 - <<'PY'
import sys
import torch

print("Python:", sys.version.split()[0])
print("PyTorch:", torch.__version__)
print("CUDA build:", torch.version.cuda)
print("CUDA available:", torch.cuda.is_available())
print("GPU:", torch.cuda.get_device_name(0))
print("BF16 supported:", torch.cuda.is_bf16_supported())
PY
```

容器预检报告驱动 580.105.08、CUDA 13.0、49140 MiB 显存。系统 Python 是 3.12.3，预装 PyTorch 为 2.8.0+cu128，CUDA 和 BF16 都可用。后面的项目环境会单独使用 Python 3.11，因此这里先确认 GPU 能用，不需要改系统 Python。

![数据盘、GPU、CUDA 与 BF16 的预检输出](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/db9872e9191644cc91a7d6234e5f2431~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=jNvXwkgkNKXFY4mO32%2Bv7VSllQY%3D)

容器预检时的 Python 版本是系统层提供的版本，后面通过 uv 建立的项目环境会使用 3.11。两者可以同时存在，不需要卸载系统 Python；只要之后激活仓库的 .venv，推理脚本就会由项目解释器启动。这里先确认 CUDA available 和 BF16 supported 都为 True，才继续安装项目依赖。

## 二、给 SenseNova-U1 单独建 Python 环境

### 1. 安装 uv，再用仓库锁文件同步依赖

U1.6 项目环境我没有从 U1.5 复制过来，而是直接按 SenseNova-U1 仓库的锁文件创建。之前 U1.5 遇到过音频依赖与 CUDA 动态库不匹配的问题，这次把 Python 项目放进独立的 .venv 里，先确认依赖状态再下载模型。

如果系统里还没有 uv，可以执行：

```
curl -LsSf https://astral.sh/uv/install.sh -o uv-installer.sh
sh uv-installer.sh
source "$HOME/.local/bin/env"
uv --version
```

进入数据盘克隆仓库，然后同步 Python 3.11 环境：

```
cd "$U16_ROOT/repo"
git clone --depth 1 https://github.com/OpenSenseNova/SenseNova-U1.git
cd SenseNova-U1
uv sync --locked --python 3.11
source .venv/bin/activate
uv pip check
```

![安装 uv 并创建 U1.6 Python 环境的过程](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/d4122b5ff69a48c59416a99d182c51a9~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=7YehZ09H8kO2Ksl4JNgL%2BOfNlJw%3D)

uv sync 返回后，仓库里会有自己的 .venv。后续每个终端都要重新激活它，再运行项目命令；我当时遇到的 pip 模块报错也发生在这套环境里，具体检查方式放在下一步。

### 2. 确认环境结果，不要被 No module named pip 带偏

我第一次在这个 .venv 里运行 python -m pip，终端返回 No module named pip。这里缺的是 pip 模块，不代表 torch 或 CUDA 没装好；这个环境由 uv 管理，依赖检查应使用 uv pip check。

实际结果是 Python 3.11.18、PyTorch 2.8.0+cu128、CUDA build 12.8，CUDA available 和 BF16 supported 都返回 True，55 个已安装包兼容。容器驱动报告 CUDA 13.0，PyTorch wheel 使用 CUDA 12.8；这两项来自不同层次，本次以 PyTorch 能访问 GPU 和推理完成作为实际验证。

![Python 3.11、PyTorch、CUDA、BF16 和 uv pip check 结果](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/1af0741d7d38425ca23c5103147bd1a6~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=RNv18toYB8PKxAQlvcEh8wycyJA%3D)

后来我重新执行导入检查，确认 Python、PyTorch 和 GPU 都来自 U1.6 项目环境。看到 pip 模块缺失时，不需要立刻重装 PyTorch；先检查 sys.executable 和 torch.**version**，再用 uv pip check 看包关系。实际结果里 **55 个包兼容，CUDA 返回 True**，说明这次报错只指向 pip 命令，不是模型依赖整体失效。

我没有为了消除这条报错额外往环境里补装 pip，因为推理并不要求通过 python -m pip 启动。确认 torch 导入、CUDA 状态和 uv 的依赖检查都通过后，就按仓库要求继续下载权重，减少对已安装依赖的改动。

## 三、从 Hugging Face 切换到 ModelScope 下载权重

### 1. 先判断错误发生在网络还是模型文件

环境通过后，我开始下载 U1.6 BF16 分片。第一次从 Hugging Face 下载，终端返回：

```
Error: Local entry not found. [Errno 101] Network is unreachable
```

关键信息是 **Network is unreachable，说明服务器到下载端点的网络请求没有打通**；这条错误不能证明仓库不存在，也不是显存不足。我没有继续重试同一条命令，先测试另一个下载站点。

![Hugging Face 下载报 Network is unreachable](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/82a516b511b1403d9c9589b80d9bff91~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=hZ2etmlmckIt7IHpbtiR6CciUls%3D)

这条错误把排查范围指向当前服务器到 Hugging Face 下载端点的连接。我先不改模型 ID，也不继续等同一个请求重试，转而检查 ModelScope 是否能返回 HTTP 响应；这个检查只用来判断站点连通性，不能代替真正的模型下载。

此时模型文件还没有开始写入目标目录，错误发生在建立远端连接的阶段，后面的模型加载和显存还没有参与进来。

我用 curl 检查 ModelScope 首页，收到 HTTP 302 响应后，再去下载实际模型。首页返回响应只说明这个站点能连通，目标权重能否取到还要看模型下载任务本身。

```
curl -I --connect-timeout 10 https://modelscope.cn
```

![ModelScope 首页连通性检查返回 HTTP 302](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/82de124a58cb4004ba88fc399acfac40~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=z7jJMVTJydI678JcAWuAPJ00Th8%3D)

HTTP 302 是首页把请求重定向到站点页面的响应，不是模型文件下载结果。确认站点有响应后，我仍然用官方模型 ID 启动快照任务；如果仓库名称或权限有问题，下载任务会在访问模型时给出另一类错误。把站点测试和真实模型下载分成两步，排错时就不会把“首页能打开”误写成“权重已到服务器”。

所以我把这个响应当作继续测试的信号，而不是下载完成的凭据。只有 ModelScope 客户端报告目标仓库的快照目录，才进入下一步推理。

### 2. 下载 U1.6 快照并等到任务真正结束

确认 ModelScope 首页有响应后，我在已激活的 Python 环境安装客户端，然后把模型保存到工作区：

```
cd "$U16_ROOT/repo/SenseNova-U1"
source .venv/bin/activate
uv pip install modelscope
set -o pipefail
modelscope download \
  --model SenseNova/SenseNova-U1.6-8B-MoT \
  --local_dir "$U16_ROOT/models/SenseNova-U1.6-8B-MoT" \
  2>&1 | tee "$U16_ROOT/logs/python-weight-download-modelscope.log"
```

下载日志显示快照共有 20 个文件，进度到 35% 时，几个约 4.8GB 的 safetensors 分片正在传输。看到数字开始变化后，我让下载器继续运行，没有把中途进度当成完成状态。

![ModelScope 正在下载 U1.6 分片权重](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/96a7e9381b4449a5940fe7c7f71d3a74~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=gwAqoQNokqpu7%2B5EsBz5spT%2Fp7U%3D)

这个进度仍是 7/20，权重快照还没准备好。大分片传输时进度更新不一定连续，我就让当前下载任务继续运行，并通过 tee 保留日志；没有另起一个进程写同一目录。等 shell 提示符重新出现后，再检查 20/20 和 Snapshot ready 路径。这次**完整下载约 44 分钟**，快照落在 /root/autodl-tmp/sensenova-u16/models/SenseNova-U1.6-8B-MoT。

只要下载进程还没有退出，我就不会把目标目录交给推理脚本；推理日志和下载日志分开保存，也方便判断问题发生在传输阶段还是模型加载阶段。

![ModelScope 的 20 个文件全部下载完成](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/8278adc4d6714062aa9259a9e84a6521~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=%2B4GfGD3mqRE%2FMIdRoZlkGPgYWhQ%3D)

确认快照目录后，我把模型路径原样传给 Python 脚本，不改名也不挪到 ComfyUI 的 checkpoints 目录。两个入口使用的文件组织方式不同，Python 这一套是 BF16 多文件快照；ComfyUI 那边要准备独立的 INT8 单文件。现在先用 Python 环境里的官方示例确认当前快照能被完整加载。

## 四、运行第一条 Python 文生图命令

### 1. 先用固定参数验证模型和输出路径

权重目录准备好后，我先不加 LoRA 或其他组件，只用官方文生图示例跑一张基础图。输入描述、画布比例、步数、显存模式和输出位置都写在命令里，方便回头复现：

```
cd "$U16_ROOT/repo/SenseNova-U1"
source .venv/bin/activate
set -o pipefail
start_time=$(date +%s)
python examples/t2i/inference.py \
  --model_path "$U16_ROOT/models/SenseNova-U1.6-8B-MoT" \
  --prompt "A cinematic mountain lake at sunrise, realistic photography." \
  --bucket 4m \
  --aspect_ratio 1:1 \
  --num_steps 50 \
  --vram_mode balanced \
  --attn_backend sdpa \
  --output "$U16_ROOT/outputs/u16-python-t2i.png" \
  2>&1 | tee "$U16_ROOT/logs/python-t2i.log"
python_exit=${PIPESTATUS[0]}
end_time=$(date +%s)
elapsed_seconds=$((end_time - start_time))
printf 'python_exit=%s\nelapsed_seconds=%s\n' "$python_exit" "$elapsed_seconds" | tee -a "$U16_ROOT/logs/python-t2i.log"
test "$python_exit" -eq 0
```

执行结果里，权重加载到 1116/1116，分辨率为 2048×2048，PNG 写入 outputs/u16-python-t2i.png，**python\_exit=0，耗时约 98 秒**。这里要等推理命令退出，再检查文件是否生成；只看到权重加载完成，还不能说明图已经写出来。

![Python 推理命令、权重加载、退出码和输出文件](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/514779c0ec65427596a18b6a8c7fc747~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=%2BCEd4cABo9igsrl4tBWqQF2R6iU%3D)

我把命令输出同时送到终端和日志文件，`PIPESTATUS[0]` 取的是推理程序状态，后面的 `test` 则在退出码不为 0 时让这段命令明确失败。遇到报错时，日志里会留下同一轮的加载进度和异常信息，排查时不必依赖终端滚屏记录。

### 2. 打开 PNG，再判断这次运行是否完成

我用桌面预览打开 outputs/u16-python-t2i.png，确认它不是空文件，山湖日出图也和这次输入的场景对应。命令日志、退出码和实际图片都对得上后，Python 推理链路才算跑通。

![Python 路线生成的山湖日出图片](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/02d9a0132bb946d4ad7fa9fb03f7e783~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=80NSRn2W3yVGGL6iIzA2s4PFjZc%3D)

这张图在这里作为部署结果：脚本能够加载 BF16 分片，并把 PNG 写到指定目录。它不是 U1.5 与 U1.6 的效果对照；那类比较还要固定输入描述、尺寸、随机种子和采样设置，再单独记录多次生成结果。

### 3. 单独采样 GPU，别把利用率当成显存

显存记录来自另一次相同参数的运行。我在新终端重新 export U16\_ROOT，再启动每秒一次的采样；推理结束后按 Ctrl+C 停止：

```
export U16_ROOT=/root/autodl-tmp/sensenova-u16
mkdir -p "$U16_ROOT/logs"
nvidia-smi --query-gpu=timestamp,memory.used,utilization.gpu \
  --format=csv -l 1 > "$U16_ROOT/logs/python-gpu-monitor.csv"
```

这轮采到 93 个样本，显存峰值为 8633 MiB，GPU 利用率多次达到 100%。**100% 是利用率，不是显存占用百分比**；这组数据只对应当时的输入、画布和采样参数，不能直接推到其他分辨率。

![Python 推理期间的 GPU 利用率和显存采样](https://p9-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/e40b2318a35e4a11ab1609e279f484d5~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1796812643&x-signature=BLrzGQSGphp9eA4LNnBHZrRwmd0%3D)

## 五、Python 路线跑通后，留下这组可复现记录

这次 Python 部署确认了几件事：ModelScope 能把 U1.6 快照下载到数据盘，独立的 Python 3.11 环境能调用 CUDA，官方脚本可以保存一张 2048×2048 PNG。**Hugging Face 的 Errno 101 按网络不可达处理；uv 环境缺少 pip 模块时，用 uv pip 检查依赖。**

本篇只记录 Python 命令行路线。服务器规格、模型目录、下载日志和输出路径都留在数据盘；下一步如果切换到 ComfyUI，要准备的是另一种 INT8 单文件 checkpoint，不能把这里的 BF16 分片改个名字直接使用。

参考资料：

> U1.6 涉及到的开源地址如下：
>
> GitHub：[github.com/OpenSenseNo…](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2FOpenSenseNova%2FSenseNova-U1 "https://github.com/OpenSenseNova/SenseNova-U1")
>
> Hugging Face：[huggingface.co/collections…](https://link.juejin.cn/?target=https%3A%2F%2Fhuggingface.co%2Fcollections%2Fsensenova%2Fsensenova-u16 "https://huggingface.co/collections/sensenova/sensenova-u16")
>
> ComfyUI：[huggingface.co/Comfy-Org/S…](https://link.juejin.cn/?target=https%3A%2F%2Fhuggingface.co%2FComfy-Org%2FSenseNova-U1 "https://huggingface.co/Comfy-Org/SenseNova-U1")
>
> ModelScope：[www.modelscope.cn/collections…](https://link.juejin.cn/?target=https%3A%2F%2Fwww.modelscope.cn%2Fcollections%2FSenseNova%2FSenseNova-U16 "https://www.modelscope.cn/collections/SenseNova/SenseNova-U16")
>
> SenseNova Studio：[unify.light-ai.top/home?model=…](https://link.juejin.cn/?target=https%3A%2F%2Funify.light-ai.top%2Fhome%3Fmodel%3Du16-lite "https://unify.light-ai.top/home?model=u16-lite")
