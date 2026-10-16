---
title: "Introducing Reflection Beam: an open-weight model for agentic coding on AWS"
source: "AWS Machine Learning Blog"
category: "综合"
score: 85
published: "2026-10-16T23:23:10+08:00"
link: "https://aws.amazon.com/blogs/machine-learning/introducing-reflection-beam-an-open-weight-model-for-agentic-coding-on-aws/"
tags: ["Reflection Beam", "开源权重", "Agentic编码"]
---

# Introducing Reflection Beam: an open-weight model for agentic coding on AWS

Reflection AI发布开源权重模型Beam，稀疏MoE共5010亿参数、230亿激活，支持百万token上下文，已在AWS SageMaker上线。

[阅读原文](https://aws.amazon.com/blogs/machine-learning/introducing-reflection-beam-an-open-weight-model-for-agentic-coding-on-aws/)

## 内容

[Reflection AI](https://reflection.ai/) introduced Beam, an open-weight model for agentic coding and long-horizon tasks such as maintaining code, using tools, interpreting results, and completing multi-step workflows. The open-weight release gives developers and researchers control over the runtime, deployment environment, and customization process.

In this post, we explain Reflection’s vision and show how you can deploy Beam on AWS. Start with an Amazon SageMaker JumpStart real-time endpoint for a fully managed path. When you need Kubernetes-native control over distributed GPU infrastructure, use [Amazon SageMaker HyperPod Inference](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-model-deployment.html) with JumpStart, SGLang, or vLLM. We also explain how Beam’s 501 billion total parameters shape checkpoint storage, weight memory, sharding, and parallelism, while its 23 billion active parameters influence per-token compute.

At launch, Beam is available in Amazon SageMaker JumpStart in US East (N. Virginia) and US East (Ohio).

## Reflection’s vision for open intelligence

Reflection’s mission is to [make intelligence open and accessible to all](https://reflection.ai/about) through open model weights, published research, and open source software. Its [full AI stack](https://reflection.ai/solutions) spans models, core software, production infrastructure, and applications. Beam brings this approach to developers building software engineering and agentic systems.

## About Reflection Beam

Beam is a sparse mixture-of-experts model for resolving software issues, modifying code, calling tools, and acting on intermediate results. It has 501 billion total parameters and 23 billion active parameters, and Reflection reports an effective context length of 1 million tokens.

Reflection releases Beam’s weights through Hugging Face under the Apache 2.0 license. Beam 1.0 is available in BF16, FP8, and NVFP4 checkpoint variants. These formats provide different memory footprints and hardware compatibility. You can deploy the model with the AWS managed JumpStart container configuration or inspect and customize the model with SGLang or vLLM in your AWS environment.

## Understand the deployment architecture

Choose the serving path that meets your control and scaling requirements.

1. Start with a **SageMaker JumpStart real-time endpoint** when you want an AWS managed model package, endpoint, and invocation API without operating Kubernetes.
2. Use **JumpStart on HyperPod Inference** when you want the AWS managed container and model configuration on a HyperPod cluster orchestrated by Amazon Elastic Kubernetes Service (Amazon EKS).
3. Use **SGLang or vLLM on HyperPod Inference** when you need to control the serving image, runtime arguments, quantization, or distributed execution.
4. Size the deployment for checkpoint storage, weight memory, KV cache, context length, batching, runtime overhead, and the supported parallelism.
5. Define the expected concurrency and latency targets, then configure replicas, caching, routing, and autoscaling from measured workload behavior.

The JumpStart real-time path packages the model, container, and endpoint behind a managed deployment workflow. The HyperPod path exposes the cluster and serving runtime so that you can control distributed execution, caching, routing, and scaling.

The following diagram shows the components used by the HyperPod path. Beam can be sourced through SageMaker JumpStart, Hugging Face Hub, or an optional Amazon Simple Storage Service (Amazon S3) mirror. The distributed workers use the AWS managed JumpStart container or a custom SGLang or vLLM runtime.

[![Architecture diagram showing Beam sourced from SageMaker JumpStart, Hugging Face Hub, or an optional Amazon S3 mirror into Amazon SageMaker HyperPod Inference, with the Inference Operator managing local model and image caching and the Inference Gateway and Endpoint Picker routing requests to distributed JumpStart, SGLang, or vLLM workers monitored by Amazon CloudWatch.](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-1-1.png)](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-1-1.png)

Figure 1: Distributed Beam deployment with Amazon SageMaker HyperPod Inference

## Prerequisites

You need:

* An AWS account with permissions for your selected SageMaker deployment path and its supporting AWS Identity and Access Management (IAM), networking, and storage resources.
* Access to Beam through SageMaker JumpStart or one of the Beam 1.0 checkpoint repositories on Hugging Face.
* Acceptance of the model terms, the AWS Command Line Interface (AWS CLI), and Python 3.11 or later.
* GPU quota and capacity for a supported Beam configuration.

## Plan and obtain GPU capacity

Beam’s 501 billion total parameters require a multi-GPU deployment. BF16 has the largest weight-memory requirement, so plan a multi-node configuration with enough aggregate GPU memory for the weights and runtime overhead. For FP8, use `ml.p5.48xlarge` with NVIDIA H100 GPUs or `ml.p5e.48xlarge` and `ml.p5en.48xlarge` with H200 GPUs. For NVFP4, use `ml.p6-b200.48xlarge` with NVIDIA B200 GPUs. Confirm that the released checkpoint, runtime, and parallel layout support the selected instance type.

1. Calculate memory for weights, KV cache, and runtime overhead for one replica, then confirm the estimate with a load test.
2. Choose an AWS Region that supports the required accelerated instance.
3. Check the service quota and available capacity for the selected instance type. Use on-demand capacity when available, or use a [SageMaker training plan](https://docs.aws.amazon.com/sagemaker/latest/dg/reserve-capacity-with-training-plans.html) as a short-term reservation for scheduled work.
4. Allow time for image transfer, weight download, shard loading, and runtime initialization.

## Path 1: Get started with a SageMaker JumpStart real-time endpoint

Use a JumpStart real-time endpoint first when you want the shortest path from the model catalog to a managed HTTPS endpoint. The sample supports the BF16, FP8, and NVFP4 model IDs through one variant-aware command. Its README and Python file are the source of truth for supported instance types, request schema, deployment command, and cleanup command.

1. Clone the sample repository.

   ```
   git clone https://github.com/aws-samples/sagemaker-genai-hosting-examples.git
   ```
2. Enter the SageMaker JumpStart deployment sample directory.

   ```
   cd sagemaker-genai-hosting-examples/01-models/ReflectionAI/Beam-1.0-501B-A23B-NVFP4/
   ```
3. Create and activate a Python virtual environment.

   ```
   python3 -m venv .venv
   source .venv/bin/activate
   ```
4. Install the sample dependency.

   ```
   python -m pip install -r requirements.txt
   ```
5. Run the bounded deployment, invocation, and cleanup lifecycle for FP8.

   ```
   python jumpstart_real_time.py \
   --variant fp8 \
   --endpoint-name reflection-beam-fp8-smoke
   ```

   The command deploys the FP8 endpoint, sends a short request, prints the response, and cleans up the endpoint. Use `bf16` or `nvfp4` to select another checkpoint variant; NVFP4 is the default when you omit `--variant`. Use the Python functions in the README when you need to keep an endpoint running.

## Path 2: Deploy with SageMaker HyperPod Inference

Use HyperPod Inference when you need Kubernetes-native control over distributed GPU infrastructure. You can use the AWS managed JumpStart container configuration or deploy Beam with SGLang or vLLM. The [HyperPod Inference deployment sample README](https://github.com/aws-samples/sagemaker-genai-hosting-examples/tree/main/SageMakerHyperpod/reflection-beam) and its configuration files are the source of truth for released manifests, model and image identifiers, supported runtime versions, and commands.

Before you begin, configure `kubectl` access to an EKS-orchestrated HyperPod cluster with the HyperPod Inference Operator and required add-ons. You also need the cluster virtual private cloud (VPC), subnets, security groups, access to the selected Beam and runtime artifacts, and local NVMe capacity if you enable model caching. Use an isolated Hugging Face access token if the selected repository requires authentication.

Deploy a pinned Beam revision from Hugging Face Hub for development and experimentation. For production deployments and model caching, copy the checkpoint to Amazon S3 or Amazon FSx. [HyperPod model and image caching](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-model-deployment-model-caching.html) can preload weights onto node-local NVMe storage and pre-pull the serving image.

The [HyperPod Inference Gateway](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-model-deployment-inference-gateway.html) provides an OpenAI-compatible interface and routes requests across replicas. HyperPod Inference also supports [managed tiered KV caching and intelligent routing](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-model-deployment-caching-routing.html). These are among the [Amazon SageMaker Inference capabilities introduced in 2026](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-inference-2026-year-to-date-launches-in-review/).

The next diagram expands the model preparation and runtime request flow. When model caching is enabled, the Inference Operator warms eligible nodes with the selected weights and serving image. At runtime, the Inference Gateway and Endpoint Picker can direct each request to a suitable JumpStart-managed, SGLang, or vLLM replica.

[![Detailed HyperPod flow showing the Inference Gateway, Endpoint Picker, routing signals, Inference Operator, host-local model cache, and JumpStart-managed, SGLang, or vLLM replicas.](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-2-1.png)](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-2-1.png)

Figure 2: HyperPod model caching and request routing

### Prepare deployment artifacts

Use immutable inputs so that you can reproduce deployment and performance results.

1. Use the JumpStart model release recorded in the deployment sample.
2. Choose the BF16, FP8, or NVFP4 checkpoint for a custom runtime.
3. For a custom runtime, keep the public Beam commit SHA and image digest in the sample release configuration.
4. Mirror the released image into a private Amazon Elastic Container Registry (Amazon ECR) repository only when your cluster cannot pull the upstream image or your organization requires an approved registry.
5. Keep tokens, generated secrets, private model IDs, registry credentials, and unpublished results out of the repository.

### Choose a serving path

Start with SageMaker JumpStart unless your workload requires a specific inference runtime or configuration.

|  |  |  |
| --- | --- | --- |
| **Serving path** | **Use it when** | **What you manage** |
| SageMaker JumpStart | You want an AWS-managed container and model configuration with less runtime maintenance. | Select the Beam model version, supported instance type, endpoint configuration, and scaling policy. |
| SGLang or vLLM | You need a specific inference runtime or configuration, such as custom runtime arguments, parsers, quantization, or parallelism. | Pin the supported runtime image, model revision, parser configuration, and distributed execution settings. |

### Deploy with SageMaker JumpStart

SageMaker JumpStart reduces container integration work while HyperPod retains control over cluster capacity, scaling, and observability.

1. In SageMaker Studio, open the **JumpStart model catalog**.
2. Under **All public models**, choose **Beam**.
3. Choose **SageMaker HyperPod** as the deployment target.
4. Select the cluster and Kubernetes namespace.
5. Enter an endpoint name, and choose **Deploy**.
6. Confirm the deployment status before invoking the endpoint with the released JumpStart request schema.

For an infrastructure-as-code workflow, use the released JumpStart configuration in the HyperPod sample. You can inspect the [reflection-beam-jumpstart.yaml manifest template](https://github.com/aws-samples/sagemaker-genai-hosting-examples/blob/main/SageMakerHyperpod/reflection-beam/reflection-beam-jumpstart.yaml) before configuring the deployment.

1. Clone the sample repository, and enter the HyperPod Beam directory.

   ```
   git clone https://github.com/aws-samples/sagemaker-genai-hosting-examples.git
   cd sagemaker-genai-hosting-examples/SageMakerHyperpod/reflection-beam/
   ```
2. Create the local configuration files described in the README.

   ```
   cp config/deployment.env.example config/deployment.env
   cp config/release.env.example config/release.env
   ```
3. Validate the JumpStart configuration before changing the cluster.

   ```
   python hyperpod_tool.py \
     --config config/deployment.env \
     --config config/release.env \
     validate jumpstart
   ```
4. Deploy the JumpStart configuration.

   ```
   python hyperpod_tool.py \
     --config config/deployment.env \
     --config config/release.env \
     deploy jumpstart \
     --timeout-seconds 1800
   ```

The helper renders and applies the released `JumpStartModel` resource without writing populated release values to disk.

### Deploy with SGLang or vLLM

Choose SGLang or vLLM when you need direct control over the serving runtime. Before configuring the deployment, inspect the [reflection-beam-sglang.yaml manifest template](https://github.com/aws-samples/sagemaker-genai-hosting-examples/blob/main/SageMakerHyperpod/reflection-beam/reflection-beam-sglang.yaml) or the [reflection-beam-vllm.yaml manifest template](https://github.com/aws-samples/sagemaker-genai-hosting-examples/blob/main/SageMakerHyperpod/reflection-beam/reflection-beam-vllm.yaml). The sample README remains the source of truth for released values and commands.

1. Clone the sample repository.

   ```
   git clone https://github.com/aws-samples/sagemaker-genai-hosting-examples.git
   ```
2. Enter the HyperPod Beam directory.

   ```
   cd sagemaker-genai-hosting-examples/SageMakerHyperpod/reflection-beam/
   ```
3. Create the local configuration files described in the README.

   ```
   cp config/deployment.env.example config/deployment.env
   cp config/release.env.example config/release.env
   ```
4. Validate the selected configuration before changing the cluster.

   ```
   python hyperpod_tool.py \
     --config config/deployment.env \
     --config config/release.env \
     validate sglang
   ```
5. Deploy Beam, and wait for a terminal deployment state.

   ```
   python hyperpod_tool.py \
     --config config/deployment.env \
     --config config/release.env \
     deploy sglang \
     --timeout-seconds 1800
   ```

   Replace `sglang` with `vllm` to use vLLM. The helper validates the selected settings, applies the rendered manifest without writing release values to disk, waits with a fixed timeout, and prints diagnostics if deployment fails.

## Invoke Beam

Invoke JumpStart endpoints with the released model request schema. For SGLang or vLLM, use the bounded smoke test included in the HyperPod sample.

### Invoke the deployed endpoint

1. Install the sample client dependency.

   ```
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```
2. Run a private health check and short request with the recommended starting sampling settings.

   ```
   python hyperpod_tool.py \
   --config config/deployment.env \
   smoke sglang \
   --prompt "List three checks for a healthy model deployment." \
   --temperature 1.0 \
   --top-p 0.7
   ```

   Replace `sglang` with `vllm` for a vLLM deployment. The helper selects a ready worker, opens a temporary port-forward, checks endpoint health, sends the request, and closes the port-forward.

The response resembles the following:

```
1. Confirm that the endpoint reports ready.
2. Send a short inference request.
3. Review the service logs for startup errors.
```

For an authenticated Inference Gateway, use the bearer-token procedure in the HyperPod sample README. Keep credentials out of source code, manifests, and command history.

## Measure and tune performance

1. Test each serving path with repeated, representative coding and tool-use requests at the expected concurrency.
2. Record the Beam model version, image digest, instance type, precision, context length, parallelism, serving arguments, cache state, and test repetitions.
3. Measure request success rate, p50 and p95 time to first token, time per output token, end-to-end latency, and aggregate output tokens per second.
4. Tune batch size, KV cache allocation, replica count, autoscaling, and model and image caching from those results.
5. Recheck output quality after changing precision or quantization.

## Clean up

Delete resources when you finish testing to avoid ongoing charges.

1. For a SageMaker JumpStart real-time endpoint, follow the cleanup instructions in the SageMaker JumpStart deployment sample README.
2. For JumpStart, SGLang, or vLLM on Amazon SageMaker HyperPod Inference, follow the cleanup instructions in the HyperPod Inference deployment sample README.
3. Delete a dedicated HyperPod or Amazon EKS cluster created for the walkthrough.
4. Delete unused cached weights, mirrored artifacts, load balancers, log groups, temporary IAM roles, and captured inference data.

## Conclusion

Reflection Beam gives developers an open-weight model designed for agentic coding and multi-step tasks. Start with a SageMaker JumpStart real-time endpoint for a fully managed deployment. Use SageMaker HyperPod Inference with JumpStart when you need Kubernetes-native infrastructure control without managing the serving container, or choose SGLang or vLLM when you need a custom runtime.

Use the [SageMaker JumpStart deployment sample](https://github.com/aws-samples/sagemaker-genai-hosting-examples/tree/main/01-models/ReflectionAI/Beam-1.0-501B-A23B) or the [HyperPod Inference deployment sample](https://github.com/aws-samples/sagemaker-genai-hosting-examples/tree/main/SageMakerHyperpod/reflection-beam), then follow the instructions.

To learn more about Reflection AI and its vision for open intelligence, visit [Reflection AI](https://reflection.ai/about) and read [Introducing Beam](https://reflection.ai/blog/introducing-beam).

## Resources

* Reflection Beam checkpoint variants: [BF16](https://huggingface.co/reflection/Beam-1.0-501B-A23B), [FP8](https://huggingface.co/reflection/Beam-1.0-501B-A23B-FP8), and [NVFP4](https://huggingface.co/reflection/Beam-1.0-501B-A23B-NVFP4)
* [SageMaker JumpStart deployment sample](https://github.com/aws-samples/sagemaker-genai-hosting-examples/tree/main/01-models/ReflectionAI/Beam-1.0-501B-A23B)
* [HyperPod Inference deployment samples with JumpStart, vLLM, and SGLang](https://github.com/aws-samples/sagemaker-genai-hosting-examples/tree/main/SageMakerHyperpod/reflection-beam)
* [Deploy foundation models from SageMaker JumpStart to HyperPod Inference](https://docs.aws.amazon.com/sagemaker/latest/dg/sagemaker-hyperpod-model-deployment-deploy.html)
* [Amazon SageMaker Inference 2026 year-to-date launches in review](https://aws.amazon.com/blogs/machine-learning/amazon-sagemaker-inference-2026-year-to-date-launches-in-review/)

---

## About the authors

![Clement Perrot](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-3-1.jpg)

### Clement Perrot

[Clement](https://www.linkedin.com/in/clementperrot/?isSelfProfile=false) is Founding Applied AI at Reflection AI. Before joining Reflection AI, he worked in the Generative AI Innovation Center at AWS and founded AI and consumer hardware startups, two of which were acquired.

![Florent Gbelidji](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-4.jpg)

### Florent Gbelidji

[Florent](https://www.linkedin.com/in/florentgbelidji/) is Open Source Engineering Lead and Member of Technical Staff at Reflection AI. Before joining Reflection AI, he led Hugging Face’s cloud partnership with AWS and worked as a machine learning engineer helping companies build open-source AI solutions.

![Daniel Quang](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-5.jpg)

### Daniel Quang

[Daniel](https://www.linkedin.com/in/dxq/) is a Solutions Architect on the Frontier AI Startups team at AWS, where he helps the world’s largest and most strategic generative AI startups scale their infrastructure on AWS. He holds a PhD in Computer Science from the University of California, Irvine, with a research focus on machine learning and bioinformatics.

![Hadrien Almela](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-6.jpg)

### Hadrien Almela

[Hadrien](https://www.linkedin.com/in/hadrienalmela/?isSelfProfile=false) is a Senior Frontier AI Account Manager in the AWS Startup team, helping top AI startups build technical integrations and global go-to-market partnerships. He has eight years of experience in the startup landscape. Hadrien lives in San Francisco, California, and enjoys diving, surfing, and traveling to exotic places.

![Dan Ferguson](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-7.jpg)

### Dan Ferguson

[Dan](https://aws.amazon.com/blogs/machine-learning/author/frgud/) is a Senior Worldwide Specialist Solutions Architect for Generative AI at AWS, based in New York. He helps customers integrate machine learning and generative AI workloads efficiently, effectively, and sustainably.

![Daniel Wirjo](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-8.jpg)

### Daniel Wirjo

[Daniel](https://www.linkedin.com/in/wirjo/) is a Solutions Architect at AWS, focused on AI and SaaS startups. As a former startup CTO, he enjoys collaborating with founders and engineering leaders to drive growth and innovation on AWS. Outside of work, Daniel enjoys taking walks with a coffee in hand, appreciating nature, and learning new ideas.

![Sureshkumar Natarajan](https://d2908q01vomqb2.cloudfront.net/f1f836cb4ea6efb2a0b1b99f41ad8b103eff4b59/2026/10/15/ML-22133-9.jpg)

### Sureshkumar Natarajan

[Sureshkumar](https://www.linkedin.com/in/sureshkumar-natarajan-39a56523/) is a Senior Technical Account Manager at Amazon Web Services. He helps enterprise customers accelerate their cloud modernization journeys and is part of the Technical Field Community for Next Generation Developer Experience supporting AWS Transform custom.
