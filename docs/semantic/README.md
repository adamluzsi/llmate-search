# Semantic document similarity: findings and design inputs

Research date: 2026-12-27. Start here for the evidence; the resulting design is in [design.md](design.md). Where the detailed reports propose different things, this page takes precedence, and the design takes precedence over this page.

> **Project decision:** "chunk" below is a research finding, not our design. We never rely on a model adapter's chunking to compare texts. The library analyses a note for its subjects and domains and embeds one sub-text per subject ([search design §2](../design.md#2-sub-texts-a-note-split-by-subject)).

## Bottom line

The parts are proven, but **I found no published method or deployed system that produces your tiers ("heavily related / a bit / same domain only") for whole documents**. The library therefore has to measure and calibrate the tier boundaries. No model gives them for free.

The evidence points to a layered design: cheap cached signals decide the clear cases without a model call, and an LLM judge explains or settles the hard ones.

| Decision | Confidence | Evidence |
|---|---|---|
| A raw cosine value is not a degree of relatedness. Fit thresholds per model and corpus | High | [S40](sources/s40-steck-cosine-similarity.md), [S43](sources/s43-bge-model-card.md), [S48](sources/s48-price-of-scale.md) |
| Comparing vectors is cheap. Creating them is the expensive step | High | [S64](sources/s64-tphakala-simd.md), [S78](sources/s78-sbert-pretrained-models.md) |
| Keep a word-based signal next to the embedding | Medium-high | [S20](sources/s20-topic-is-not-agenda.md), [S21](sources/s21-reviewer-assignment-gold-standard.md), [S81](sources/s81-crossnews-ua.md), [S83](sources/s83-pubmed-similar-articles.md) |
| Treat near-duplicates as a separate, word-overlap problem | Medium | [S87](sources/s87-henzinger-near-duplicates.md) |
| Compare long documents chunk by chunk, in both directions | Medium | [S22](sources/s22-aspire-multi-vector-similarity.md), [S23](sources/s23-sdr-long-document-similarity.md), [S82](sources/s82-wuedevils-semeval2022.md) |
| Turn signals into tiers with a model fitted on labelled pairs | Medium | [S3](sources/s3-semeval2022-task8.md), [S80](sources/s80-hanley-matryoshka-news.md), [S82](sources/s82-wuedevils-semeval2022.md) |
| Explain with an LLM judge that follows a rubric and quotes both documents | Medium | [S5](sources/s5-umbrela.md), [S14](sources/s14-aspectsim.md), [S52](sources/s52-llm-relevance-labels.md) |
| The exact tier definitions, and the test for "same domain only" | Low, untested | My proposal below |

## How hard the problem is

The closest benchmark is SemEval-2022 Task 8: pairs of news articles rated on a 4-point "same story?" scale.

- Annotators agreed well (Krippendorff's α 0.77). The winning system reached r = 0.818, and the best single annotator 0.88 on a different set of pairs [S3](sources/s3-semeval2022-task8.md).
- Cosine from an off-the-shelf multilingual-E5-base reached only r = 0.604. Fine-tuned on graded pairs plus synthetic data, the same model reached 0.817, on a subset of the official test pairs [S80](sources/s80-hanley-matryoshka-news.md).
- The chance of ranking a pair above a level boundary higher than one below it (AUROC) rose from 0.80–0.85 to 0.91–0.94 with that fine-tuning [S80](sources/s80-hanley-matryoshka-news.md).

Your "same domain only" case is the weak spot. Across four embedders, 45–52% of a paper's top-10 neighbours shared its sub-field, but only 15–21% shared its research agenda (one preprint, proxy labels) [S20](sources/s20-topic-is-not-agenda.md). SemEval systems also erred often when two articles matched on place, time, entities and narrative but not overall [S3](sources/s3-semeval2022-task8.md).

## Proposed approach

**Superseded by [design.md](design.md)**, which lets only the LLM assign a level until there are labelled pairs to fit thresholds on. The rest of this section is kept as the research proposal.

This section is **my inference**. It has not been tested.

```mermaid
flowchart TD
    A[Two documents] --> B{"Same text, or heavy word overlap?"}
    B -- yes --> D[duplicate]
    B -- no --> C[Fast signals from cached profiles]
    C --> T[Tier model fitted on labelled pairs]
    T -- confident --> R[Tier, matched passages, shared terms]
    T -- "borderline, or reason requested" --> J[LLM judge with aspect rubric and quotes]
    J --> V[Code checks quotes and derives the tier]
    V --> E[Tier, reason, evidence]
```

**Cached once per document:** content hash, shingle fingerprint, term weights, chunk vectors with byte offsets, one document vector.

**Fast signals per pair:**

1. Dot product of the normalised document vectors.
2. Coverage: for each chunk of A its best match in B, averaged, and the reverse. Two numbers, so "B contains A" is visible.
3. Weighted shared terms (TF-IDF or BM25). This needs term statistics from a background corpus.
4. Where signals 1 and 2 fall among random pairs and among same-domain pairs. The idea comes from speaker verification [S45](sources/s45-as-norm.md); I found no test of it on text.

**Tiers** ([relatedness.md](relatedness.md) splits `heavily_related` in two; start merged):

| Tier | Fast signals should show (hypothesis) | The judge must find |
|---|---|---|
| `duplicate` | near-verbatim overlap | not needed |
| `heavily_related` | high coverage both ways, well above same-domain pairs | a link between claims central to both |
| `partially_related` | a few strong passage matches, low coverage | a specific link that is secondary in at least one |
| `same_domain_only` | above random pairs but not above same-domain pairs, only common terms shared | shared field or vocabulary, no specific link |
| `unrelated` | looks like a random pair | no shared field and no link |
| `uncertain` | signals disagree | evidence does not hold up |

Report two things separately from the tier: **direction** (A covers B, but not the reverse) and **disagreement**. Two documents can be heavily related and contradict each other, and embeddings handle negation [S53](sources/s53-nevir.md), numbers [S54](sources/s54-numeracy-gap.md) and contradiction [S55](sources/s55-contradiction-cosine.md) badly.

**The reason ("why related"):**

- **Every time, at no extra model cost:** the best-matching passage pairs and the shared rare terms. Present them as shared content, not as proof. In two sentence-level user studies, readers shown alignment-based explanations agreed with the system's scores more often [S16](sources/s16-interpretable-sts.md).
- **On demand:** the LLM judge. Ask for aspect scores before the overall one [S52](sources/s52-llm-relevance-labels.md). Require quotes from both documents and check in code that they exist, which still does not prove they support the claim [S17](sources/s17-verifiability.md).
- **Test the judge before trusting it.** Tuned against gold labels, an LLM judge at Bing beat typical crowd labels at 1/20 of the cost [S52](sources/s52-llm-relevance-labels.md). But GPT-4o agreed only fairly with human assessors on 4-grade passage relevance [S5](sources/s5-umbrela.md), and LLM judges can be swayed by inserted keywords or instructions [S7](sources/s7-alaofi-fooled.md). Small open models did weakly [S14](sources/s14-aspectsim.md), [S81](sources/s81-crossnews-ua.md).

## Speed

| Operation | Cost | Source |
|---|---|---|
| Compare two 1024-d vectors, plain Go, Raspberry Pi 5 | 861 ns | [S64](sources/s64-tphakala-simd.md) |
| Compare 10 chunks with 10 chunks | under 0.1 ms (derived from the row above) | — |
| Exact scan of 100k 1536-d vectors, plain Go, 8 threads, x86 | about 40 ms | [S71](sources/s71-chromem-go.md) |
| Embed one short text, small model, CPU | about 1.3–6 ms | [S78](sources/s78-sbert-pretrained-models.md) |
| LLM judge | not measured | — |

- Cache everything derived from a document.
- Store vectors as normalised `float32`, never as bytes ([sketch](representations.md)).
- Start with an exact scan: screen by document vector, then compare chunks for the shortlist. Add quantization or an ANN index only on measured need [S73](sources/s73-faiss-index-guidelines.md).
- Do not depend on SIMD. In Go 1.27 it is still experimental [S60](sources/s60-go-1-27-release-notes.md).

## Models to test first

- **Embedder:** EmbeddingGemma 2 (has a sentence-similarity prompt, 8k tokens, Apache 2.0) [S27](sources/s27-embeddinggemma-2-card.md) and Qwen3-Embedding-0.6B (32k tokens) [S28](sources/s28-qwen3-embedding-card.md). I found no independent evaluation of either on whole-document pairs.
- **Second stage:** Qwen3-Reranker [S51](sources/s51-qwen3-reranker.md), and a strong hosted LLM as the reference judge. A local judge has to earn its place.

**Traps the library should guard against:**

- Refuse to compare vectors unless model, revision, prompt, dimensions and chunking all match.
- Turn off silent truncation. Ollama truncates by default [S31](sources/s31-ollama-embed-api.md).
- Unrelated texts can look more alike as they get longer [S24](sources/s24-length-induced-embedding-collapse.md).
- A threshold fitted on single pairs fails when you take the best of many candidates [S48](sources/s48-price-of-scale.md).
- EmbeddingGemma 2 must not run in `float16` [S27](sources/s27-embeddinggemma-2-card.md).

## Before the design document: one experiment

This is what would raise the Medium and Low rows to High for your data.

1. Collect 300–500 pairs of your real documents (the size is my judgement), with many same-domain hard negatives and mixed lengths.
2. Have two people label them into the tiers independently. Merge any tiers they cannot tell apart.
3. Compare setups, cheapest first: document cosine, then add coverage, shared terms, background percentiles, a trained combiner, a reranker, and the LLM judge.
4. Measure AUROC per boundary, macro-F1, `unrelated`/`heavily_related` mix-ups and latency. Set the targets before running.
5. Keep the pairs as a regression test.

With fewer than about 1,000 pairs, use plain thresholds or logistic (Platt) calibration, not isotonic [S46](sources/s46-sklearn-calibration.md).

## Questions that change the design

These are answered in [design.md](design.md), under "Scope": English Markdown of moderate length, a hosted LLM later, and pairs before bulk.

## Detailed reports

| Report | Covers |
|---|---|
| [relatedness.md](relatedness.md) | Grading scales, tiers, explanations |
| [representations.md](representations.md) | Embedding models, long documents, Go types, embedding servers |
| [scoring.md](scoring.md) | Metrics, calibration, second-stage scoring, evaluation |
| [performance.md](performance.md) | Speed, memory, SIMD, quantization, ANN |
| [production.md](production.md) | What deployed systems use |

**Limits of this research**

- Web search was often rate-limited or empty, so there are likely gaps, especially for 2025–2026.
- Most evidence comes from news, scientific abstracts and sentence pairs.
- Several sources are preprints or were read as abstracts only. The notes in `sources/` say which.
- No experiments or benchmarks were run.
- S3 and S59, S15 and S22, and S57 and S79 are each the same work. Count them once.

## Sources

- **S3** [SemEval-2022 Task 8: Multilingual news article similarity](https://aclanthology.org/2022.semeval-1.155.pdf) — Chen et al., July 2022, accessed 2026-12-27. [Notes](sources/s3-semeval2022-task8.md)
- **S5** [UMBRELA: an open-source reproduction of the Bing relevance assessor](https://arxiv.org/html/2406.06519v1) — Upadhyay et al., June 2024, accessed 2026-12-27. [Notes](sources/s5-umbrela.md)
- **S7** [LLMs can be fooled into labelling a document as relevant](https://arxiv.org/abs/2501.17969v1) — Alaofi et al., 2024, accessed 2026-12-27. [Notes](sources/s7-alaofi-fooled.md)
- **S14** [The Critical Role of Aspects in Measuring Document Similarity](https://arxiv.org/html/2601.03435v1) — Hossain et al., January 2026, accessed 2026-12-27. [Notes](sources/s14-aspectsim.md)
- **S16** [Interpretable Semantic Textual Similarity](https://ar5iv.labs.arxiv.org/html/1612.04868) — Lopez-Gazpio et al., 2016, accessed 2026-12-27. [Notes](sources/s16-interpretable-sts.md)
- **S17** [Evaluating Verifiability in Generative Search Engines](https://arxiv.org/abs/2304.09848v2) — Liu, Zhang, Liang, 2023, accessed 2026-12-27. [Notes](sources/s17-verifiability.md)
- **S20** [Topic Is Not Agenda: A Citation-Community Audit of Text Embeddings](https://arxiv.org/html/2605.07158v1) — Yoo, May 2026, accessed 2026-12-27. [Notes](sources/s20-topic-is-not-agenda.md)
- **S21** [A Gold Standard Dataset for the Reviewer Assignment Problem](https://arxiv.org/html/2303.16750v2) — Stelmakh et al., 2025, accessed 2026-12-27. [Notes](sources/s21-reviewer-assignment-gold-standard.md)
- **S22** [Multi-Vector Models with Textual Guidance for Fine-Grained Scientific Document Similarity](https://ar5iv.labs.arxiv.org/html/2111.08366) — Mysore, Cohan, Hope, 2021, accessed 2026-12-27. [Notes](sources/s22-aspire-multi-vector-similarity.md)
- **S23** [Self-Supervised Document Similarity Ranking](https://ar5iv.labs.arxiv.org/html/2106.01186) — Ginzburg et al., 2021, accessed 2026-12-27. [Notes](sources/s23-sdr-long-document-similarity.md)
- **S24** [Length-Induced Embedding Collapse in PLM-based Models](https://arxiv.org/html/2410.24200) — Zhou et al., 2025, accessed 2026-12-27. [Notes](sources/s24-length-induced-embedding-collapse.md)
- **S27** [EmbeddingGemma 2 model card](https://huggingface.co/google/embeddinggemma-2/raw/main/README.md) — Google DeepMind, 2026, accessed 2026-12-27. [Notes](sources/s27-embeddinggemma-2-card.md)
- **S28** [Qwen3-Embedding-0.6B model card](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B/raw/main/README.md) — Qwen team, 2025, accessed 2026-12-27. [Notes](sources/s28-qwen3-embedding-card.md)
- **S31** [Ollama API: Generate embeddings](https://docs.ollama.com/api/embed) — Ollama, undated, accessed 2026-12-27. [Notes](sources/s31-ollama-embed-api.md)
- **S40** [Is Cosine-Similarity of Embeddings Really About Similarity?](https://arxiv.org/html/2403.05440v1) — Steck, Ekanadham, Kallus, 2024, accessed 2026-12-27. [Notes](sources/s40-steck-cosine-similarity.md)
- **S43** [bge-large-en-v1.5 model card](https://huggingface.co/BAAI/bge-large-en-v1.5/raw/main/README.md) — BAAI, undated, accessed 2026-12-27. [Notes](sources/s43-bge-model-card.md)
- **S45** [Trainable Adaptive Score Normalization for Automatic Speaker Verification](https://arxiv.org/html/2504.04512v1) — Choi et al., 2025, accessed 2026-12-27. [Notes](sources/s45-as-norm.md)
- **S46** [Probability calibration, scikit-learn user guide](https://scikit-learn.org/stable/modules/calibration.html) — scikit-learn developers, 2026, accessed 2026-12-27. [Notes](sources/s46-sklearn-calibration.md)
- **S48** [The Price of Scale in Proactive Memory Recall](https://arxiv.org/abs/2610.34507) — Chen, Wang, November 2026, accessed 2026-12-27. [Notes](sources/s48-price-of-scale.md)
- **S51** [Qwen3-Reranker-0.6B model card](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B/raw/main/README.md) — Qwen team, 2025, accessed 2026-12-27. [Notes](sources/s51-qwen3-reranker.md)
- **S52** [Large Language Models can Accurately Predict Searcher Preferences](https://arxiv.org/html/2309.10621v2) — Thomas et al., 2024, accessed 2026-12-27. [Notes](sources/s52-llm-relevance-labels.md)
- **S53** [NevIR: Negation in Neural Information Retrieval](https://arxiv.org/html/2305.07614v2) — Weller, Lawrie, Van Durme, 2024, accessed 2026-12-27. [Notes](sources/s53-nevir.md)
- **S54** [Revealing the Numeracy Gap in Text Embedding Models](https://arxiv.org/html/2509.05691v1) — Deng et al., 2025, accessed 2026-12-27. [Notes](sources/s54-numeracy-gap.md)
- **S55** [Temporal Validity in Retrieval Memory](https://arxiv.org/abs/2606.26511) — Yadav, June 2026, accessed 2026-12-27. [Notes](sources/s55-contradiction-cosine.md)
- **S60** [Go 1.27 Release Notes](https://go.dev/doc/go1.27) — Go team, August 2026, accessed 2026-12-27. [Notes](sources/s60-go-1-27-release-notes.md)
- **S64** [tphakala/simd README](https://raw.githubusercontent.com/tphakala/simd/main/README.md) — tphakala, undated, accessed 2026-12-27. [Notes](sources/s64-tphakala-simd.md)
- **S71** [chromem-go README](https://raw.githubusercontent.com/philippgille/chromem-go/main/README.md) — Gillé, benchmarks dated March 2024, accessed 2026-12-27. [Notes](sources/s71-chromem-go.md)
- **S73** [Faiss: Guidelines to choose an index](https://raw.githubusercontent.com/wiki/facebookresearch/faiss/Guidelines-to-choose-an-index.md) — Meta, undated, accessed 2026-12-27. [Notes](sources/s73-faiss-index-guidelines.md)
- **S78** [Sentence Transformers: Pretrained Models](https://www.sbert.net/docs/sentence_transformer/pretrained_models.html) — Sentence Transformers docs, undated, accessed 2026-12-27. [Notes](sources/s78-sbert-pretrained-models.md)
- **S80** [Hierarchical Level-Wise News Article Clustering via Multilingual Matryoshka Embeddings](https://arxiv.org/html/2506.00277v1) — Hanley, Durumeric, 2025, accessed 2026-12-27. [Notes](sources/s80-hanley-matryoshka-news.md)
- **S81** [CrossNews-UA: A Cross-lingual News Semantic Similarity Benchmark](https://arxiv.org/html/2510.19628v1) — Dementieva et al., 2025, accessed 2026-12-27. [Notes](sources/s81-crossnews-ua.md)
- **S82** [WueDevils at SemEval-2022 Task 8](https://aclanthology.org/2022.semeval-1.175.pdf) — Wangsadirdja et al., 2022, accessed 2026-12-27. [Notes](sources/s82-wuedevils-semeval2022.md)
- **S83** [PubMed User Guide](https://pubmed.ncbi.nlm.nih.gov/help/) — National Library of Medicine, 2026, accessed 2026-12-27. [Notes](sources/s83-pubmed-similar-articles.md)
- **S87** [Finding near-duplicate web pages: a large-scale evaluation of algorithms](https://api.openalex.org/works/doi:10.1145/1148170.1148222?select=title,publication_date,authorships,abstract_inverted_index) — Henzinger, 2006, accessed 2026-12-27. [Notes](sources/s87-henzinger-near-duplicates.md)
