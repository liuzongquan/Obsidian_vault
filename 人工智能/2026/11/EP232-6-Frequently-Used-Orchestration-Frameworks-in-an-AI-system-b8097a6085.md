---
title: "EP232: 6 Frequently Used Orchestration Frameworks in an AI system"
source: "ByteByteGo Newsletter"
category: "人工智能"
score: 70
published: "2026-11-08T00:30:58+08:00"
link: "https://blog.bytebytego.com/p/ep232-6-frequently-used-orchestration"
tags: ["编排框架", "LangGraph", "Agent系统"]
---

# EP232: 6 Frequently Used Orchestration Frameworks in an AI system

ByteByteGo梳理AI系统中六种常用编排框架，如LangGraph等。

[阅读原文](https://blog.bytebytego.com/p/ep232-6-frequently-used-orchestration)

## 内容

## [A state-of-the-art, fully assembled agent harness (Sponsored)](https://go.bytebytego.com/aws-bsa_110726)

[![](https://substackcdn.com/image/fetch/$s_!OpQ_!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fddb7aa2b-6862-4499-b2ca-7021d90700cc_2400x1256.png)](https://go.bytebytego.com/aws-bsa_110726)

Match or beat harnesses on accuracy with 28% fewer tokens. Strands harness is open source and ships with benchmarked defaults for the system prompt, tools, memory, sessions, and context management, so you can skip wiring up a harness piece by piece.

Spin it up from the CLI or in a few lines of Python or TypeScript. Nothing is a black box: swap model providers, override any default, or drop down to the SDK primitives with no rewrite. Then validate before you ship with 25+ built-in evaluators.

From idea to production with fewer tokens wasted.

[Get started](https://go.bytebytego.com/aws-bsa_110726)

---

This week’s system design refresher:

* 6 frequently used orchestration frameworks in an AI system
* Top 6 Cost Optimization Strategies in AI Systems
* How a SQL Query Executes Inside a Database
* How does a request actually travel through Claude Code?

---

## 6 frequently used orchestration frameworks in an AI system

[![Image](https://substackcdn.com/image/fetch/$s_!3b7A!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fded076f5-1d02-49c3-ac12-adff29fdd143_2484x3002.jpeg "Image")](https://substackcdn.com/image/fetch/$s_!3b7A!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fded076f5-1d02-49c3-ac12-adff29fdd143_2484x3002.jpeg)

Orchestration in an AI system manages tasks across agents, handles failures, shared memory and context.

1. LangGraph: This uses a graph-based technique where workflows are represented as nodes and edges determine the state transitions.
2. CrewAI: A role-based abstraction technique is used here. Agents are assigned a defined role and goal that enables them to work on the tasks sequentially or via a manager agent .
3. Microsoft Agent Framework: This framework is designed to handle organizational workflows. It also uses graphs with built-in branching, checkpoints, and human intervention pauses.
4. OpenAI Agents SDK: An LLM driven runtime approach is used, where an agent decides whether it should delegate control to other agent or retain execution to complete the task itself.
5. Google ADK: Hybrid control approach is used where a developer defines a strategy to run tasks and a root agent splits and distributes tasks to sub-agents.
6. Claude Agent SDK: No separate layer for orchestration exists. It lives inside an agent which gathers context, works with tools, evaluates and keeps going until no calls left.

---

## Top 6 Cost Optimization Strategies in AI Systems

Your AI bills can grow quickly. The diagram below shows the top 6 techniques to make your AI system less expensive.

[![](https://substackcdn.com/image/fetch/$s_!dTMB!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe2136557-40c3-4634-bf2d-70eea7872e73_2484x3002.png)](https://substackcdn.com/image/fetch/$s_!dTMB!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe2136557-40c3-4634-bf2d-70eea7872e73_2484x3002.png)

Prompt caching: This technique caches stable prefixes like system prompts and tool schemas. This means the model can skip redundant computation on requests with a shared prefix.  
  
Model routing: A router sends simple queries to a small model and hard requests to a frontier model. Since a lot of queries are simple in practice, this can save a lot of money.  
  
Batch API: This technique processes large jobs asynchronously by batching the requests first and then sending them. Providers often offer discounts on batch requests.  
  
Semantic cache: We use an embedding model to cache queries. When there is a hit, the stored answer will be reused instead of calling the model again.  
  
Trim the context: This technique trims the conversation history. This prevents sending the whole conversation every time, which can be costly.  
  
Smaller model: We can also use techniques like distillation or quantization to convert a large model into a smaller model.  
  
Over to you: Which of these techniques are most useful in production?

---

## [INFER/CON: Meet the People Building the AI Stack (Sponsored)](https://go.bytebytego.com/datadog_110726)

[![](https://substackcdn.com/image/fetch/$s_!UJ_w!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbcfbf01b-b5b2-45fd-8ca3-a9fe97854996_1600x840.png)](https://go.bytebytego.com/datadog_110726)

Join AI engineers, researchers, founders, and technical leaders at INFER/CON on November 16 in San Francisco. Convened by Datadog, this one-day conference brings together speakers from Anthropic, Together AI, Inferact, Fireworks AI, and more. Explore inference performance, production reliability, evaluation, and the economics of AI alongside the people building and operating these systems. Expect technical conversations, practical perspectives, and opportunities to connect with peers tackling similar challenges.

Attendance is free and by application only; all applications are subject to approval.

Use exclusive code to apply: **Byte/VIP**

[Apply to attend](https://go.bytebytego.com/datadog_110726)

---

## How a SQL Query Executes Inside a Database

[![Image](https://substackcdn.com/image/fetch/$s_!VdZe!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F044535fb-39e0-4c57-9a11-5f71eaaf2974_2484x3002.png "Image")](https://substackcdn.com/image/fetch/$s_!VdZe!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F044535fb-39e0-4c57-9a11-5f71eaaf2974_2484x3002.png)

Parse and validate: The database parses the SQL to check it is syntactically correct and the referenced objects, columns, and data types are valid. It converts the SQL into a logical query tree.

Rewrite and Transform: The database simplifies and restructures the query tree so it can be executed efficiently.

Optimize and choose a plan: The database evaluates the most efficient way to run the query. It compares different execution plans and selects the best plan that is supposed to use the least time and resources.

Execute the plan tree: The database runs the selected plan operations, like filtering, joining, and sorting, typically from the bottom of the parse tree to the top to produce the results.

Access cache and storage: The database retrieves the required data during execution from the cache when it is available or reads from the storage when it is not.

Return rows: The final result is formatted and sent back to the client.

---

## How does a request actually travel through Claude Code?

Most of us type a prompt and watch the magic happen. The diagram below shows what's really going on behind the curtain, based on the Claude Code source code.

[![](https://substackcdn.com/image/fetch/$s_!yVrf!,w_1456,c_limit,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe22c1706-e217-45fb-9156-72ce11785cc1_1270x1536.jpeg)](https://substackcdn.com/image/fetch/$s_!yVrf!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe22c1706-e217-45fb-9156-72ce11785cc1_1270x1536.jpeg)

Let's trace one real request: "Fix the failing test in auth.test.ts."

Step 1: The user sends a prompt to Claude Code through their interface.  
Step 2: The interface (CLI, IDE, or SDK) wraps the prompt with repo and file context and hands it to the agent loop as a request.  
Step 3: The agent loop plans the next move and proposes an action: Edit(auth.ts, lines 42–58).  
Step 4: The permission system checks the proposed action against the rules.  
Step 5: The approved action becomes a tool call: Edit(auth.ts, patch), dispatched to the matching tool.  
Step 6: The tool runs in the execution environment (shell, cloud, or sandbox) as a real syscall.  
Step 7: The execution returns a tool result back to the agent loop.  
Step 8: The agent persists the turn to state and streams the final message to the user.

The whole system is just this loop, repeated until the model stops asking for tools.

Over to you: which step in this loop do you think is the hardest one to get right when building your own coding agent?
