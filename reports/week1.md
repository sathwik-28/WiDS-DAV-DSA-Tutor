# Week 1 Report: arangi sathwik (sathwik-28)

> Copy this file to `reports/week1.md` and fill it in. Short and honest beats long and polished.
> Tables and numbers are great; "I'm not sure why" is a perfectly good answer if you explain what you tried.

## Setup
- LLM provider and model: groq and openai/gpt-oss-120b
- Embedding model:
- Levels completed per task (e.g. T0: 1-2-3, T1: 1-2, ...): T0 1-2 , T1 1-2

## Task 0: First LLM call
- Best hallucination caught (question / LLM answer / correct answer / why it went wrong):Can Dijkstra's algorithm handle negative edge weights if there are no negative cycles?/ No. The classic Dijkstra’s algorithm is **not guaranteed to work** when any edge weight is negative, even if the graph contains no negative‑weight cycles. The algorithm’s correctness proof relies on the fact that once a vertex is removed from the priority queue (i.e., “settled”), the shortest‑path distance to that vertex is final. Negative edges can break that property./the theoritical exp is correct but the counter example doesnot counter the claim / the llm is not actually reasoning/verifing the counterexample .
- What changing the system prompt did: when the prompt changed there is a very vast diffrence in the length or amount of breifing in the answer according to the type of user we made the system for.
- *(Level 3)* average latency, tokens per call, temperature experiment:

## Task 1: Corpus and chunking
| | fixed-size | heading-based |
|---|---|---|
| Chunks | 1,858 | 1,048 |
| Minimum size | 108 | 31 |
| Median size | 1,000 | 966 |
| Maximum size | 1,000 | 15,775 |

- A badly cut fixed-size chunk and why it would hurt search:
  1. In `algebra/fft.md`, a word was split between two chunks (`poly` / `hm presented here`).
  2. In `algebra/big-integer.md`, a mathematical expression got split between two chunks.

  Because of this, a chunk might not make much sense on its own, and search results may lose some context.

- One design decision I made, and why:

  I used overlapping chunks so that the next chunk retains some part of the previous one instead of completely losing that context.

- Observation:
  Heading-based chunking produced fewer chunks, but some sections became very large. The largest chunk was 15,775 characters because I skipped Level 3, which handles section sizes.


## Task 2: BM25
- Worked example result (your scores for "negative weights"):
- Queries where BM25 worked / failed, and why:
- *(Level 3)* speed before/after, library comparison, best k1/b:

## Task 3: Embeddings
| query | BM25 good? | embeddings good? |
|---|---|---|
| | | |

- When does each win, in your own words?
- *(Level 3)* cache, model comparison:

## Task 4: Benchmark and evaluation
**All questions:**

| retriever | recall@1 | recall@3 | recall@5 | recall@10 | mrr |
|---|---|---|---|---|---|
| bm25 | | | | | |
| dense | | | | | |

**My 10 questions:** (same table)

**5 failures analyzed:**
1.
2.
3.
4.
5.

*(Level 3)* experiment tables (chunking, k1/b, models, hybrid), failure categories with counts, and your recommendation:

## Task 5: RAG with citations
- Summary line from `compare_baseline.py`:
- RAG clearly better (question + why):
- Plain LLM better or equal (question + why):
- RAG failed (question + why):
- *(Level 3)* refusal rate on unanswerable questions, citation faithfulness (x/10), prompt experiments:

## Reflection
- The most surprising thing this week:
- What still feels fuzzy:
- 3 questions for my mentor:
  1.
  2.
  3.
