<!-- Reference for the invention-screener skill. General patterns only: no citations, named products, papers or patents by design.
Not prior art, not a prior-art search, not legal advice, not a patentability opinion. Never introduce specific prior art to the user. -->

# Advanced search

## What counts
- Retrieval and answer delivery over a body of content: keyword, vector and hybrid retrieval, fusion and reranking, retrieval-augmented generation (chunking, query rewriting, citations), agent-style iterative retrieval, and enterprise and answer-engine search.

## Common or crowded approaches
- Using retrieval-augmented generation for a domain.
- Using hybrid (keyword + vector) search.
- Using a vector database.
- Adding a reranker.
- Summarising retrieved documents with a language model, or adding citations.

## Where real advances tend to be
- A specific retrieval, ranking or fusion method with a defined scoring function, compared against keyword, vector and hybrid baselines on a named test set.
- A chunking or context-preserving method with a defined rule and a measured recall or failure-rate gain.
- A reranking or verification method with a defined acceptance rule and measured error rates.
- Permission-aware indexing or retrieval with a defined enforcement mechanism.
- Iterative or agent-style retrieval with a defined stopping rule and a measured cost versus quality trade-off.
- Structured or graph retrieval with defined construction and traversal rules.

## Questions to ask (adapt into plain language)
- What content, chunking method, embedding model and baseline?
- What recall, ranking quality or failure rate, on what test set and sample size?
- What does each query cost in latency and money, and how does it scale?
- How are permissions enforced: at indexing, retrieval or generation?
- What happens when the answer isn't in the content?

## Red flags
- No test set or baseline.
- "Hallucination-free" claims.
- Retrieval claims with no chunking, retrieval or reranking detail.
- Citation claims with no verification method.
- Agent-style retrieval with no cost or latency data.

