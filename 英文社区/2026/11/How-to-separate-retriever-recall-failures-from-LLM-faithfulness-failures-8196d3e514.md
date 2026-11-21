---
title: "How to separate retriever recall failures from LLM faithfulness failures in a RAG evaluation pipeline?"
source: "AI Stack Exchange"
category: "英文社区"
score: 65
published: "2026-11-22T01:07:28+08:00"
link: "https://ai.stackexchange.com/questions/50866/how-to-separate-retriever-recall-failures-from-llm-faithfulness-failures-in-a-ra"
tags: ["RAG评估", "检索召回", "忠实性"]
---

# How to separate retriever recall failures from LLM faithfulness failures in a RAG evaluation pipeline?

提问者求助如何在RAG评测中区分检索召回失败、生成忠实性失败与指标污染。

[阅读原文](https://ai.stackexchange.com/questions/50866/how-to-separate-retriever-recall-failures-from-llm-faithfulness-failures-in-a-ra)

## 内容

I am building an automated evaluation pipeline for a Retrieval-Augmented Generation (RAG) system using Python (and Ragas / DeepEval / custom LLM-as-a-judge). Right now, I evaluate end-to-end Answer Correctness across a golden dataset of 150 (query, ground\_truth\_answer, ground\_truth\_chunk\_ids) examples.

The problem:
When end-to-end accuracy drops after a change (e.g., tweaking chunk size or updating the system prompt), my aggregate metrics don't clearly isolate where the regression happened:

1. Retriever recall failure: The top-k retrieved chunks missed the required information, so the LLM either refused to answer or guessed.
2. Generator faithfulness failure: The retriever fetched the right chunk(s), but the LLM ignored the context, hallucinated extra facts, or contradicted the retrieved text.
3. Metric pollution: When retrieval fails (Context Recall = 0), running downstream faithfulness/groundedness judges on empty or irrelevant context skews my overall faithfulness average—even though the generator prompt itself didn't regress.
   Minimal Reproducible Example:
   Here is a simplified version of how my evaluation dataset and scoring loop are currently structured:

```
eval_samples = [
    {
        "query": "What is the warranty period for the Pro model battery?",
        "ground_truth_chunk_ids": ["doc_14_chunk_3"],
        "ground_truth_answer": "The Pro model battery has a 2-year warranty.",
        # Case A: Retriever missed doc_14_chunk_3, LLM hallucinated an answer
        "retrieved_chunks": [
            {"id": "doc_02_chunk_1", "text": "The Standard model has a 1-year warranty."}
        ],
        "generated_answer": "The Pro model battery comes with a 1-year warranty."
    },
    {
        "query": "Can I use international plugs with the charging dock?",
        "ground_truth_chunk_ids": ["doc_09_chunk_2"],
        "ground_truth_answer": "Yes, the dock supports 100-240V input with a plug adapter.",
        # Case B: Retriever succeeded, but LLM hallucinated a restriction
        "retrieved_chunks": [
            {"id": "doc_09_chunk_2", "text": "The charging dock supports 100-240V worldwide voltage with a physical plug adapter."}
        ],
        "generated_answer": "No, the charging dock only works with 110V US outlets."
    }
]

def evaluate_pipeline(samples):
    results = []
    for s in samples:
        retrieved_ids = {c["id"] for c in s["retrieved_chunks"]}
        target_ids = set(s["ground_truth_chunk_ids"])
        
        recall = len(retrieved_ids & target_ids) / len(target_ids)
        # Currently runs unconditionally even when recall == 0
        faithfulness = run_llm_faithfulness_judge(
            context=[c["text"] for c in s["retrieved_chunks"]],
            answer=s["generated_answer"]
        )
        results.append({"recall": recall, "faithfulness": faithfulness})
    return results
```

What I am looking for:

1. Gated vs. decoupled evaluation: Is it standard practice to gate generator metrics (like Faithfulness and Answer Relevance) on a minimum Context Recall threshold (e.g., only computing generator faithfulness on samples where recall == 1.0), or should I inject oracle ground\_truth\_chunks into the generator as a separate diagnostic pass?
2. Handling valid abstentions: In Case A above, if the LLM properly responds "I don't have enough information" when retrieval fails, most NLI/LLM faithfulness judges penalize or misclassify the refusal. How should abstentions be scored so retriever failures aren't double-counted as generator failures?
3. Failure taxonomy reporting: Are there established patterns or libraries (in Ragas, DeepEval, or custom pytest suites) for bucketed confusion-matrix reporting (e.g., Retrieval Miss vs. Groundedness Failure vs. Correct Abstention)?
