# Topic classifiers

> **Part of [the search design](../design.md) since 2026-12-27**, which wins where they differ (§6). A classifier reads the whole-note vector, and `TextTags` became one part of a stored `Labeling`.

Draft design · 2026-12-27 · nothing here is measured yet

Builds on the [tagging design](../cataloguing/tagging-system/tagging-system.md) and the [semantic similarity research](../semantic/README.md).

## Summary

- A classifier is plain Go: **one logistic regression per tag**, over the text embedding we already compute. No LLM call and no ML library.
- The LLM is the teacher. Each of its verdicts, "no" included, becomes training data.
- A trained tag gets **two thresholds**: below one the answer is "no", above the other "yes", and in between the LLM decides. A new tag always goes to the LLM.
- Start with **domain** classifiers. A topic classifier only pays off once the topic has tens of examples.
- The LLM interface needs **one new method**, `ToTextTags`.

The main limit: the few-example evidence comes from sentence classification with 2–4 mostly balanced classes, not from many rare topics over notes.

## Given

- The relation that matters is **same topic**: for an input task text, find the notes that potentially relate to it.
- English only. Translation is part of document preparation.
- Texts are not extremely long. Books are rare and out of focus; they could be split into chapters.
- A hosted LLM comes later. For now only the role interface is designed.

## 1. Are they worth it?

A topic needs examples before it can have a classifier. With 1,000 notes, 2 topics per note and 200 topics, a topic has 10 notes on average. With 15 domains and 1.5 per note, a domain has 100. (Arithmetic on assumed numbers.)

Classifiers also save less than the tagging design suggests. A note is judged once, so the LLM costs at most one call per note, and with hundreds of tags at least one is likely to be unsure. The real savings are:

1. **Backfilling:** a trained tag can be applied to every stored note without LLM calls.
2. **Latency** on input tasks.
3. **Shorter candidate lists** in the calls that remain.

They also have to beat plain similarity. If unfiltered vector search already finds the right notes, classifiers add no recall.

Where they can help (inference): in one preprint on papers, raw embedding neighbours shared a sub-field far more often than a research agenda ([semantic research](../semantic/README.md), "How hard the problem is"). A classifier learns which parts of the embedding matter for one topic, and can learn that a terse task and a descriptive note are about the same thing. It cannot recover what the embedding lost.

## 2. Which classifier

One binary classifier per tag:

- a text can have several topics;
- a new tag trains one new classifier and leaves the others alone;
- each tag gets its own thresholds;
- domains are tags too, so there is one mechanism. Don't run topic classifiers only after a domain matched, because a missed domain would hide all its topics.

**Evidence.** Penalised logistic regression on LLM embeddings matched or beat GPT-4 on most of 17 tasks with "tens" of examples [S1](sources/s1-tens-of-shot.md). The fine print matters:

- "Tens" means about 60–75 examples per class to beat GPT-4 on most datasets, with embeddings from a generative model and the task written into the prompt (§1).
- Ordinary embedding models did worse. With 100 examples in total, mean accuracy was 0.75 (ada2) and 0.73 (BGE), against 0.77 for GPT-4 (table 3).

On a 25-domain taxonomy, logistic regression trained on GPT-4's labels matched GPT-4 at picking the primary domain (accuracy 0.640 against 0.638). When assigning several domains, the distilled classifiers found 58–73% of the human labels and GPT-4 itself 75% ([TnT-LLM](../cataloguing/tagging-system/sources/s3-tnt-llm.md), tables 3–4). Expect a classifier to inherit its teacher's misses and add some of its own.

**Cost** (arithmetic): 300 tags × 1536 dimensions is 0.46 million multiply-adds and 1.8 MB of weights. Scaled from 861 ns per 1024-d comparison on a Raspberry Pi 5 ([semantic research](../semantic/README.md), "Speed"), that is under half a millisecond per text.

### Alternatives

| Option | Verdict |
|---|---|
| LLM judges everything | The starting point. No training, but latency on every task and no free backfill |
| Similarity to the tag definition | For shortlisting only. Embedding-only label retrieval scored 11–40 rank-precision@5 on very large label sets ([Infer–Retrieve–Rank](../cataloguing/tagging-system/sources/s4-infer-retrieve-rank.md), table 1) |
| Nearest centroid of a tag's examples | For shortlisting with few examples. One centre probably suits a broad topic poorly |
| k-nearest labelled texts | No training and instant updates, but probably harder to threshold. Worth benchmarking against |
| TF-IDF and a linear model | Needs no embedding. Used by [arxiv-sanity-lite](../semantic/sources/s92-arxiv-sanity-lite.md) and [Semantic Scholar](../semantic/sources/s88-semantic-scholar-platform.md), with no effectiveness reported. Benchmark later |
| SetFit | Built for few examples, but it fine-tunes the embedding model [S2](sources/s2-setfit.md), which a hosted embedding API normally won't allow |

## 3. How a text gets its tags

```mermaid
flowchart TD
    E[Text embedding] --> H{Tag has a classifier?}
    H -- no --> L[LLM judges it]
    H -- yes --> S[Score]
    S -- below lo --> N[No]
    S -- hi or above --> Y[Yes]
    S -- between --> W{Stored note or input task?}
    W -- note --> L
    W -- task --> Y
    L --> D[Store judged and chosen tags]
    D -. training data .-> S
```

- **Tasks take "unsure" as yes.** An extra candidate is cheap and a missed one is not.
- **Tags without a classifier, on a task:** ask the LLM if the task can wait. Otherwise skip them; the unfiltered search channel covers it.
- **Long texts:** chunking to fit the model is the embedding adapter's job, and is never relied on to improve similarity. If a subject inside a note must be found on its own, the library analyses the note for its subjects and domains and creates a sub-text for each ([search design §2](../design.md#2-sub-texts-a-note-split-by-subject)).

Set the thresholds from out-of-fold scores (k-fold cross-validation):

- `lo`: at least 95% *(start)* of positives score at or above it;
- `hi`: at least 90% *(start)* of texts scoring at or above it are positives. Precision depends on how rare the topic is, so check it on texts in their natural mix, not only on shortlists;
- no classifier below 20 positives *(start)*, and no `hi` if the precision target is out of reach;
- `lo` stays off until the tag's recall can be shown (§6). Until then the classifier may say "yes" but not "no".

A weak classifier has a wide band and keeps asking the LLM. The band narrows as data grows.

## 4. Training data

| For a given text, the tag was | It counts as |
|---|---|
| offered to the LLM and chosen | positive |
| offered and not chosen | negative |
| never offered | unknown, **not** negative |

So store which tags were judged. The `Labeling` sketch in the tagging design needs a `Judged []TagID` field for this.

- Never train on rule hits alone.
- Human corrections override the LLM.
- Negatives from shortlists are all near misses. Also judge some random notes against the tag, so the classifier sees ordinary text.
- Weight the classes, since positives are rare.
- The labels are the asset and the weights are disposable. A new embedding model, prompt or dimension means re-embed and retrain. A changed tag definition means judge again.

**A new tag:** shortlist the stored notes nearest its definition, let the LLM judge them, train once there are enough positives, then backfill the rest with the classifier.

## 5. Training

- L2-regularised logistic regression on unit vectors, fitted by gradient descent. Choose the penalty by cross-validation and start weak: on 4096-d embeddings the results barely depended on it, and the weakest penalty did best [S1](sources/s1-tens-of-shot.md), §4.
- Scores from different tags are not comparable. To rank or cap tags, calibrate each one with Platt scaling; isotonic regression needs about 1,000 samples ([notes](../semantic/sources/s46-sklearn-calibration.md)).
- The input is `TextEmbedding.Vector`, holding unit-length `float32` vectors. How to treat more than one is not decided yet.

## 6. Measuring

Two traps:

1. **Recall looks better than it is** when measured only on shortlisted texts, because positives that nobody asked about are invisible. Judge an audit sample of random texts against the whole vocabulary.
2. **Few positives prove little.** To be 95% sure that recall is at least 90%, you need about 30 held-out positives with none missed, or 100 with at most 4 missed. Likewise, around 0.75 observed accuracy the 95% interval is 0.36 wide with 25 labels and 0.11 wide with 250 [S1](sources/s1-tens-of-shot.md), §3.1.

Also:

- **False tags add up.** 300 tags with a 1% false positive rate each give 3 wrong tags on an average text. Track wrong tags per text, not only precision per tag.
- **Tasks are not notes.** A classifier fitted on notes may miss on tasks. Measure them separately and include judged tasks in training.
- **Agreeing with the LLM is not being right.** Keep a small human-checked set.

Run a new classifier in shadow mode first: score and compare with the LLM, but don't act on it.

## 7. Interface and code

Added to `LLM` in `search.go`:

```go
ToTextTags(ctx context.Context, text Text, candidates []Tag) (TextTags, error)
```

with `TextTags` and `Tag.Definition` in `entities.go`.

- **A closed choice:** the LLM may not invent aliases, and every candidate it leaves out is a usable "no".
- **An error instead of a partial answer:** a skipped candidate would be learned as "no".
- **No scores:** thresholds live in the classifiers.
- **`ModelID`:** records which model decided, so that embedding and judging can use different models.

Left out until a use case needs them: proposing new tags, drafting definitions, and comparing two texts (the fine comparator).

The classifier itself is neither an LLM concern nor a port. A sketch:

```go
// TagClassifier is plain domain logic: no LLM, no I/O.
type TagClassifier struct {
	TagID   TagID
	ModelID ModelID // embedding model the weights were fitted on
	Weights []float32
	Bias    float32
	Lo, Hi  float32 // score < Lo: no; score >= Hi: yes; otherwise unsure
}
```

## 8. Build order

1. Judging loop: the LLM judges each note against shortlisted tags; store what was judged and chosen.
2. Human-checked set and audit sample.
3. Domain classifiers in shadow mode.
4. Turn their thresholds on, then add topics as they gather examples.

## Open questions

- How many notes and topics do you expect? This decides whether topic classifiers ever get enough data.
- Can an input task wait for one LLM call? If so, the task side needs no classifiers.

## Sources

New for this report:

- **S1** [Logistic Regression makes small LLMs strong and explainable "tens-of-shot" classifiers](https://arxiv.org/html/2408.03414v2) — Buckmann and Hill, 2024-10-04 (v2), accessed 2026-12-27. [Notes](sources/s1-tens-of-shot.md)
- **S2** [Efficient Few-Shot Learning Without Prompts](https://arxiv.org/abs/2209.11055) — Tunstall et al., 2022-09-22, accessed 2026-12-27, abstract only. [Notes](sources/s2-setfit.md)

Other links go to notes from the earlier tagging and semantic research.
