---
title: "Data + AI Anywhere: AlloyDB Omni integration with local models"
source: "Google Cloud Blog"
category: "人工智能"
score: 80
published: "2026-11-24T01:00:00+08:00"
link: "https://cloud.google.com/blog/products/databases/alloydb-omni-integration-with-local-models/"
tags: ["AlloyDB Omni", "Gemma 4", "本地模型"]
---

# Data + AI Anywhere: AlloyDB Omni integration with local models

Google 宣布 AlloyDB Omni 可直连本地部署的 LLM（如 Gemma 4、Qwen3.8），从而在自有基础设施上构建 Agent 能力。

[阅读原文](https://cloud.google.com/blog/products/databases/alloydb-omni-integration-with-local-models/)

## 内容

Open models like Gemma 4 from Google DeepMind are a great option to keep your data local. But how can a local AI model integrate with on-premises data?

[AlloyDB Omni](https://cloud.google.com/alloydb/omni?e=48754805), Google’s 100% PostgreSQL-compatible database that runs anywhere, now integrates with locally hosted large language models (LLMs). With AlloyDB Omni, you can build agentic experiences on your own infrastructure and on your own terms. Whether it’s in the cloud, in your datacenter, or even on your laptop, you can have data plus AI anywhere.

## **Built-in AI for your local environment**

AlloyDB Omni is a downloadable, run-anywhere edition of AlloyDB that easily deploys to your own infrastructure, including on-premises. AlloyDB Omni packs powerful, built-in AI, including the same ScaNN indexing technology powering Google Search. When you pair AlloyDB Omni with a model, you can store vector embeddings at scale; search them semantically; and even query the database using natural language. You can use virtually any model you like, whether that’s a frontier Cloud-hosted model like Gemini or a local model. And with locally hosted models you maintain complete control over your data environment.

## **Connecting to Gemma 4, Qwen3.8, and other local models**

You can now connect AlloyDB Omni to local models like [Gemma 4](https://deepmind.google/models/gemma/gemma-4/) and [Qwen3.8](https://huggingface.co/Qwen). No matter which model you choose, the architecture remains the same.

![1 - alloydb-omni-local-models](https://storage.googleapis.com/gweb-cloudblog-publish/images/1_-_alloydb-omni-local-models.max-1000x1000.png)

AlloyDB Omni calls a local model server directly from SQL — keeping prompts, data, and responses inside your environment.

This setup enables entirely new use cases for environments that were previously blocked from adopting agentic capabilities. If you operate an air-gapped network or have data locality requirements, you can still build intelligent applications. You can analyze local logs, generate summaries of proprietary internal documents, and power localized chatbots—all while maintaining strict data governance.

* **Keep data on-premises:** Because the database and the model sit in the same local environment, your data never crosses the public internet.
* **Reduce latency:** Processing inference requests locally minimizes network transit time.
* **Query directly via SQL:** Your standard database queries can invoke machine learning functions that process data locally. Like this:

code\_block
:   <ListValue: [StructValue([('code', "SELECT customer\_name,\r\n ai.generate('Summarize in 1 short sentence: ' || comment,\r\n model\_id => 'gemma4\_llm') AS summary\r\nFROM customer\_feedback;\r\n\r\n customer\_name | summary \r\n---------------+-----------------------------------------------------------------------\r\n Alice | The customer demands a refund for a double charge or they will cancel\r\n Bob | The user likes the product but requests dark mode support."), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5f512d7c90>)])]>

Next, you’ll see how to run queries like this yourself, step by step.

## **Get started**

You can test this integration on your own machines today. Using a Kubernetes environment we will show you how to deploy and integrate AlloyDB Omni and a local open model.

### **Step 0: Before you begin**

In this example, we will use Google Kubernetes Engine (GKE) to host the AlloyDB Omni database and local model. GKE gives us a standardized, reproducible environment but you can use the same setup on-prem or almost anywhere.

We will assume you have already setup:

1. [A GKE cluster](https://docs.cloud.google.com/kubernetes-engine/docs/quickstarts/create-cluster), and
2. Kubernetes tools [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) and [Helm](https://helm.sh/docs/intro/install/)

### **Step 1: Deploy the AlloyDB Omni Kubernetes Operator**

We will use the [AlloyDB Omni Kubernetes operator](https://docs.cloud.google.com/alloydb/omni/kubernetes/current/docs/deploy-kubernetes) to set up our AlloyDB Omni database. The Operator makes deploying and maintaining AlloyDB Omni a breeze.

code\_block
:   <ListValue: [StructValue([('code', "helm install \\\r\n cert-manager oci://quay.io/jetstack/charts/cert-manager \\\r\n --version v1.21.3 \\\r\n --namespace cert-manager \\\r\n --create-namespace \\\r\n --set crds.enabled=true \\\r\n --set global.leaderElection.namespace=cert-manager\r\n\r\nhelm install alloydbomni-operator oci://gcr.io/alloydb-omni/alloydbomni-operator \\\r\n--version 1.9.0 \\\r\n--create-namespace \\\r\n--namespace alloydb-omni-system \\\r\n$(helm install --help | grep -q -- '--rollback-on-failure' && echo '--rollback-on-failure' || echo '--atomic') \\\r\n--timeout 5m"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5f512d6c90>)])]>

### **Step 2: Create your AlloyDB Omni database**

Don’t forget to enable the `googleMLExtension`.

code\_block
:   <ListValue: [StructValue([('code', 'kubectl create namespace ai-demo\r\n\r\ncat << \'EOF\' | kubectl apply -f -\r\napiVersion: v1\r\nkind: Secret\r\nmetadata:\r\n name: db-pw-my-omni\r\n namespace: ai-demo\r\ntype: Opaque\r\ndata:\r\n my-omni: "VmVyeVN0cm9uZ1Bhc3N3b3Jk" # password "VeryStrongPassword"\r\n---\r\napiVersion: alloydbomni.dbadmin.goog/v1\r\nkind: DBCluster\r\nmetadata:\r\n name: my-omni\r\n namespace: ai-demo\r\nspec:\r\n databaseVersion: "18.4.0"\r\n primarySpec:\r\n adminUser:\r\n passwordRef:\r\n name: db-pw-my-omni\r\n features:\r\n googleMLExtension:\r\n enabled: true\r\n resources:\r\n cpu: 2\r\n memory: 4Gi\r\n disks:\r\n - name: DataDisk\r\n size: 20Gi\r\n storageClass: standard\r\n dbLoadBalancerOptions:\r\n annotations:\r\n networking.gke.io/load-balancer-type: "internal"\r\n allowExternalIncomingTraffic: true\r\nEOF'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5f512d6f10>)])]>

### **Step 3: Deploy your AI model**

We will use [Ollama](https://ollama.com/) to help us deploy our model.

In this example we deploy Gemma 4 from Google DeepMind. Or, you can modify this command to deploy Qwen3.8 – just change a few lines as noted in the comments.

code\_block
:   <ListValue: [StructValue([('code', 'cat << \'EOF\' | kubectl apply -f -\r\napiVersion: apps/v1\r\nkind: Deployment\r\nmetadata:\r\n name: ollama\r\n namespace: ai-demo\r\nspec:\r\n replicas: 1\r\n selector:\r\n matchLabels:\r\n app: ollama\r\n template:\r\n metadata:\r\n labels:\r\n app: ollama\r\n spec:\r\n containers:\r\n - name: ollama\r\n image: ollama/ollama:latest\r\n ports:\r\n - containerPort: 11434\r\n env:\r\n - name: OLLAMA\_KEEP\_ALIVE\r\n value: "-1" # keep the model in RAM\r\n - name: OLLAMA\_LOAD\_TIMEOUT\r\n value: "20m"\r\n resources:\r\n requests:\r\n cpu: "4"\r\n memory: "16Gi" # for Qwen 3.8: 24Gi\r\n volumeMounts:\r\n - name: models\r\n mountPath: /root/.ollama\r\n lifecycle:\r\n postStart:\r\n exec:\r\n command: ["/bin/sh", "-c", "(sleep 5 && ollama pull gemma4:12b) >/dev/null 2>&1 &"]\r\n # For Qwen 3.8, comment out the line above and use this one:\r\n # command: ["/bin/sh", "-c", "(sleep 5 && ollama pull qwen3.8) >/dev/null 2>&1 &"]\r\n volumes:\r\n - name: models\r\n ephemeral:\r\n volumeClaimTemplate:\r\n spec:\r\n accessModes: ["ReadWriteOnce"]\r\n resources:\r\n requests:\r\n storage: 30Gi\r\n---\r\napiVersion: v1\r\nkind: Service\r\nmetadata:\r\n name: ollama-service\r\n namespace: ai-demo\r\nspec:\r\n type: ClusterIP\r\n ports:\r\n - port: 11434\r\n targetPort: 11434\r\n selector:\r\n app: ollama\r\nEOF'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5f512d7090>)])]>

### **Step 4: Register the model with AlloyDB Omni**

Connect to your database.

code\_block
:   <ListValue: [StructValue([('code', 'kubectl exec -it -n ai-demo $(kubectl get pod -n ai-demo -l alloydbomni.internal.dbadmin.goog/task-type=database -o jsonpath=\'{.items[0].metadata.name}\') -c database -- env PGPASSWORD="VeryStrongPassword" psql -h 127.0.0.1 -U postgres'), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5f52e92e90>)])]>

Note: If you receive a connection error, you might need to wait a moment for your database to provision.

Now you should be connected to your AlloyDB Omni database with the `psql` client. Next, run the following SQL script to register your local model.

code\_block
:   <ListValue: [StructValue([('code', "CREATE EXTENSION IF NOT EXISTS google\_ml\_integration;\r\nALTER SYSTEM SET google\_ml\_integration.request\_timeout\_in\_seconds = 600;\r\nSELECT pg\_reload\_conf();\r\nCREATE OR REPLACE FUNCTION google\_ml.ollama\_llm\_input\_transform(\r\n model\_id character varying, prompt text,\r\n generation\_config json, system\_instructions json\r\n) RETURNS json AS $$\r\n SELECT json\_build\_object(\r\n 'model', CASE model\_id\r\n WHEN 'gemma4\_llm' THEN 'gemma4:12b'\r\n WHEN 'qwen3\_8\_llm' THEN 'qwen3.8'\r\n END,\r\n 'messages', json\_build\_array(\r\n json\_build\_object('role', 'system', 'content',\r\n COALESCE(system\_instructions->'systemInstruction'->'parts'->0->>'text',\r\n 'You are a helpful assistant.')),\r\n json\_build\_object('role', 'user', 'content', prompt)\r\n )\r\n );\r\n$$ LANGUAGE sql;\r\n\r\nCREATE OR REPLACE FUNCTION google\_ml.ollama\_llm\_output\_transform(\r\n model\_id character varying, response json\r\n) RETURNS text AS $$\r\n SELECT trim(regexp\_replace(\r\n response->'choices'->0->'message'->>'content',\r\n '<think>.\*?</think>', '', 's'));\r\n$$ LANGUAGE sql;\r\n\r\nCALL google\_ml.create\_model(\r\n model\_id => 'gemma4\_llm', -- and/or 'qwen3\_8\_llm',\r\n model\_request\_url => 'http://ollama-service.ai-demo.svc.cluster.local:11434/v1/chat/completions',\r\n model\_provider => 'custom',\r\n model\_type => 'llm',\r\n model\_in\_transform\_fn => 'google\_ml.ollama\_llm\_input\_transform',\r\n model\_out\_transform\_fn => 'google\_ml.ollama\_llm\_output\_transform'\r\n);"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5f52094290>)])]>

Note: If you receive a `Resource not found` error, wait a moment for the model to load.

In addition to registering your model, the above script tells AlloyDB Omni how to interpret the model’s raw output. In this example chain-of-thought (CoT) reasoning is part of the response inside `<think></think>` tags. We don’t want the CoT, so our output transform function removes it.

### **Step 5: Try it out!**

You can use functions like `ai.generate` built-in to AlloyDB Omni to connect to your local model – without ever leaving the SQL client!

code\_block
:   <ListValue: [StructValue([('code', "CREATE TABLE customer\_feedback (\r\n id SERIAL PRIMARY KEY,\r\n customer\_name TEXT,\r\n comment TEXT\r\n);\r\nINSERT INTO customer\_feedback (customer\_name, comment) VALUES\r\n('Alice', 'I was charged twice on my credit card! Please refund $49 immediately or I will cancel.'),\r\n('Bob', 'Great product, but can you please add dark mode support?');\r\n\r\nSELECT customer\_name,\r\n ai.generate('Summarize in 1 short sentence: ' || comment,\r\n model\_id => 'gemma4\_llm' /\* or 'qwen3\_8\_llm' \*/) AS summary\r\nFROM customer\_feedback;"), ('language', ''), ('caption', <wagtail.rich\_text.RichText object at 0x7f5f52230850>)])]>

## Make it your own

Try out all the AI features that AlloyDB Omni has to offer! AlloyDB Omni [supports](https://cloud.google.com/alloydb/ai?e=48754805) fast vector search, built-in AI functions, and more. [Give them a try](https://docs.cloud.google.com/alloydb/omni/containers/current/docs/overview) and build something great.
