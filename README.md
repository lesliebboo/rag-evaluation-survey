# RAG Evaluation Survey — How Do You Grade a RAG System?

A close read of the 2025 survey on evaluating retrieval-augmented
generation (RAG) systems, turned into a published explainer article, a
slide deck, and a recorded talk. The survey's core problem: RAG quality
depends on the retriever, the generator, and their interaction, so
grading one number is never enough — this project maps how the field
actually measures each part.

## Artifacts

| Artifact | Link |
| --- | --- |
| Explainer article | [How Do You Grade a RAG System? A Guide to RAG Evaluation](https://medium.com/@fuweihao101/how-do-you-grade-a-rag-system-a-guide-to-rag-evaluation-8d8818419b98) |
| Slide deck | [RAG Evaluation Slides (Speaker Deck)](https://speakerdeck.com/weihao/rag-evaluation-slides) |
| Recorded talk | [YouTube](https://youtu.be/FgK0Vuat1cw) |
| Source paper | [arXiv:2504.14891](https://arxiv.org/abs/2504.14891) |

## The paper

**Retrieval Augmented Generation Evaluation in the Era of Large
Language Models: A Comprehensive Survey** — Aoran Gan, Hao Yu, Kai
Zhang, Qi Liu, Wenyu Yan, Zhenya Huang, Shiwei Tong, Enhong Chen,
Guoping Hu (University of Science and Technology of China, with McGill
University, Tencent, and iFLYTEK), 2025, arXiv preprint.

## Summary

A RAG system pairs a retriever (finds relevant documents) with a
generator (a language model that writes the answer from them). Because
quality depends on both parts and on how they interact, the survey
builds a map of how to evaluate them.

- **Internal evaluation** checks the pipeline itself. For retrieval it
  defines relevance, comprehensiveness, and correctness. For generation
  it defines relevance, faithfulness, and correctness. It also covers
  upstream steps such as chunking and embedding models.
- **Classic metrics** come from information retrieval (Hit@K,
  Precision, Recall, F1, MRR, NDCG, MAP) and text generation (Exact
  Match, ROUGE, BLEU, METEOR, BERTScore).
- **LLM-era metrics** let a model act as the grader. Output-based
  methods read the generated text (RAGAS, FactScore, key-point recall,
  semantic perplexity). Representation-based methods look at embeddings
  and hidden states (GPTScore, ARES, Thrust).
- **External evaluation** covers safety (robustness, factuality,
  adversarial attacks, privacy, fairness, transparency) and efficiency
  (latency and cost).
- **Resources:** the survey catalogs RAG benchmarks, datasets, and
  evaluation frameworks in two tables.
- **Meta-analysis of 582 papers:** generation quality is evaluated in
  90.9% of papers and retrieval quality in 89.3%, but efficiency in
  only 47.3% and safety in only 9.1%. Classic metrics still dominate,
  while LLM-as-judge papers grew sharply (43 papers in 2024 H2).
- **Open problems:** unstable LLM judges, high evaluation cost,
  untested reasoning models, and limited language coverage.

## My take

Unstable LLM judges are the most urgent open problem. If scores change
with the judge model or prompt, results from different papers cannot be
compared. A practical fix is to report the judge, its version, and the
prompt, and to check it against a small human-labeled sample. The full
discussion is in the article linked above.

## Reference

Gan, A., Yu, H., Zhang, K., Liu, Q., Yan, W., Huang, Z., Tong, S.,
Chen, E., Hu, G. (2025). *Retrieval Augmented Generation Evaluation in
the Era of Large Language Models: A Comprehensive Survey.* arXiv
preprint arXiv:2504.14891.

By Weihao Fu.
