# llmate-search

A Go library which finds the documents relevant to a task or a conversation, among many which were processed beforehand. It has two uses:

| Use | Input | Output | Call |
|---|---|---|---|
| Task → solutions | a task, or its goal | up to N on-topic documents ordered by helpfulness, or nothing | `LookupByRelevance(ctx, task, n)` |
| Conversation → recall | the current conversation | related documents found within the search and checking limits | `LookupRelated(ctx, conversation)` |

The library's work ends at finding. What you do with a found document is up to you.

**State (2027-01-02):** for integration and evaluation. Fakes, recorded model answers, PostgreSQL tests and synthetic capacity runs check different parts of the library. They don't establish accuracy on your notes or capacity for your workload. See the [release plan](../PLAN.md).

In the code a document is a `search.Text` (an ID and Markdown or plain text), and is also called a note.

## The big picture

Do as much work as possible once per document, in the background. A query uses what that work produced, then checks and orders the candidates. What counts is finding the right documents, putting the most helpful first and giving a true reason when asked for one.

```mermaid
flowchart TD
    subgraph adding["Adding a document: slow, in the background"]
        A[Add] --> T[(Texts)]
        A --> Q[(Queue)]
        Q --> J[BackgroundJob]
        J -->|analyse by subject and embed| I[(Index)]
        J -.->|label, optional| C[(Tags)]
    end
    subgraph querying["Looking up with an assessor"]
        IN[Task or conversation] --> S[Search]
        S --> CK[Check candidates, up to five per model call]
        CK --> OUT[Related documents, or nothing]
    end
    I --> S
    C -.-> S
```

## Adding a document

With a `Queue`, `Add` saves the document and queues it, without any model call. `BackgroundJob` does the rest. Without a queue, `Add` processes the document before it returns.

```mermaid
sequenceDiagram
    participant App as Application
    participant Engine
    participant Texts
    participant Queue
    participant Job as BackgroundJob
    participant Model
    participant Index

    App->>Engine: Add(document)
    Engine->>Texts: Save
    opt Texts supplies processing states
        Engine->>Texts: Record a new pending request
    end
    Engine->>Queue: Publish a job
    Engine-->>App: done, no model calls

    Queue->>Job: next job, first in first out
    opt Texts supplies processing states
        Job->>Texts: Claim the request if still current
    end
    Job->>Texts: FindByID
    Job->>Index: FindByID
    alt new or outdated
        Job->>Model: ToSubjects, in smaller windows if needed
        Job->>Model: embed the document and each sub-text
        Job->>Index: Save
    end
    opt a Labeler is set
        Job->>Model: ToTextTags
    end
    opt Texts supplies processing states
        Job->>Texts: Record the outcome or return to pending
    end
    opt retry after a pause
        Job->>Queue: Publish another attempt for the same request
    end
    Job->>Queue: ACK
```

- **Sub-texts.** The unit of search is not the whole document but its parts about one subject, built from the document's own words.
- **Long Markdown.** If the analysis model reports that the note is too long, the engine retries in smaller groups of blocks, retaining headings and source offsets. An oversized block is indexed without inventing a subject. This fallback is marked incomplete, not silently truncated.
- **Only what changed.** A document is processed again when its text, the analysis model or prompt, or your domain list changes. Complete, current analyses are reused. Structural fallbacks are retried on later processing.
- **Transactions.** With `postgresql.Texts` and `postgresql.Queue` on the same connection, `Add` commits the note, pending request and job together. It can join your transaction. Workers recheck the source and their claim before publishing the index entry.
- **What happened to a job?** PostgreSQL supplies the optional `search.ProcessingSource`. Read `texts.ProcessingStates().FindByID(ctx, id)` after commit to distinguish `pending` and `processing` from `indexed`, `incomplete` or `failed`, even after restart. The [journal](processing.md) keeps the latest request per ID. Each new request advances its generation, even for identical text. This isn't the index generation.
- **Failures.** By default `BackgroundJob` allows ten attempts over about eight minutes for retryable failures. Invalid text and a remaining `ErrTextTooLong` aren't retried automatically. A document can be searchable but `incomplete`, for example after a labelling failure. Inspect the outcome and retry with `Schedule` or `Reprocess`.
- **Removing.** `Remove` deletes the document, its index entry and any configured metadata. `Forget` keeps the document. The journal retains `removed` or `forgotten` so old jobs don't undo the change.
- **Upgrading.** Upgrade producers and workers together. Run the repository migrations before starting them. `Texts.Migrate` steps 2 and 3 create the journal and add its source hash but don't backfill it. Use `Reprocess` with listable sources (CLI `index`) to reach missing documents. Wait for workers and check outcomes.
- **Coverage.** `CheckIndex` (CLI `check`) scans both stores and embeds one fixed query. It lists missing, stale, incomplete, invalid, orphaned or incompatible IDs. It doesn't check job status, optional enrichment or relevance.
- **Changing embedding space.** A new model, vector dimension or embedding prefix needs migration, not `Reprocess`. Follow [PostgreSQL generations](index-generations.md), [directory migration](directory-migrations.md) or the [paused procedure for other stores](integration.md#unmanaged-stores-only).

## Looking up

```mermaid
flowchart TD
    A[Input text] --> B[Split long inputs between blocks at about 2000 characters]
    B --> C["Search each piece: sub-text vectors and BM25"]
    C --> D[Take up to five more candidates]
    D --> E[Make a card of each]
    E --> F["One model call: which share a topic, and which helps most"]
    F --> G{Check more?}
    G -->|"yes: below the minimum, or still finding related ones"| D
    G -->|"no: nothing new, enough found, or none left"| J[Join the pieces]
    J --> K{Which lookup?}
    K -->|by relevance| L[Compare the best of each call, keep the first N]
    K -->|related| M[Order by probability]
    L --> N[Related documents, undecided ones, or nothing]
    M --> N
```

The usual path for a short task, with an `Assessor` and a `Ranker`:

```mermaid
sequenceDiagram
    participant App as Application
    participant Engine
    participant Embedder as Embedding model
    participant Index
    participant Texts
    participant Decider as Decision model

    App->>Engine: LookupByRelevance(task, 3)
    loop each piece of the input
        Engine->>Embedder: ToQueryEmbedding
        Engine->>Index: Best passages by vector and words, grouped by document
        loop five candidates at a time, while needed
            Engine->>Texts: Read the notes of this group
            Engine->>Index: FindByID, for each card
            Engine->>Decider: ToAssessments(piece, cards)
            Decider-->>Engine: shares a topic, score
        end
    end
    opt related documents from several calls
        Engine->>Decider: ToRanking(the best of each call)
    end
    Engine->>Texts: Recheck revisions of all checked notes
    Engine-->>App: Related, Undecided, RankErr and Coverage, or error
```

**The search** takes distinct documents in turn from the vector and word lists, keeping the best passage from each matching channel. Each piece gets up to `MaxCandidates` (default 50). A single block longer than 2,000 characters stays whole.

**The card** is what the assessor reads of a document: its title, the subjects which the search matched with their definitions, the names of its other subjects, and matched or short passages which no subject claimed. A document of up to 600 characters follows in full. A long one is normally checked by its card alone. `LookupEvidence` (experimental, off by default) adds the matched source passages under their headings. This can recover a detail lost from a summary, but can also cost more model calls.

**The decision** by default is whether the document shares a topic (probability at least 0.5), not whether it solves the task. Helpfulness scores compare documents only within the same call against the whole task. Set a `Ranker` to compare across calls. Without an assessor, or if assessment is unsupported, the model judges whole documents individually. `LookupByRelevance` with `n <= 0` returns all accepted documents, not just the best one.

**The result** holds, per document, its ID, the probability that it shares a topic with the input, and how the search found it, with the matching parts. There are no levels, reasons or quotes.

- Handle errors first. A stale passage or incompatible vector space can return `ErrOutdatedIndex`, not a negative answer.
- `Nothing()`: both `Related` and `Undecided` are empty. It says nothing about documents that weren't checked.
- `Undecided`: checked without a verdict. `RankErr`: the model couldn't finish ordering the results.
- `Coverage`: retrieved and checked counts, stop reason and whether the candidate limit was reached, per input segment. The default minimum of 10 is shared, rounded up to batches with at least one per segment when available. A segment can then stop on a batch with no accepted note, or once it has `n` for a task with `n > 0`. Set `LookupDepth` explicitly to `MaxCandidates` or more to check the whole retrieved pool of **each** segment. Even then, retrieval is bounded.

### The thorough way

`Find` and `FindRelated` return [Go iterators](integration.md#iterate-over-whole-document-judgements). When iteration starts, a model judges each candidate (up to 50 by default) on its whole text. Ranking finishes before the first result. This can take minutes on a local model.

- `Find` yields every `Match`, including clear misses. A verdict has a level (`heavily_related`, `partially_related`, `same_domain_only`, `unrelated`), a reason and quotes.
- `FindRelated` yields up to `n` related notes (all if `n <= 0`), then **all** undecided notes. Each `Finding` embeds its `Match` and sets either `IsRelated` or `IsUndecided`. The limit doesn't reduce the judging work.
- Check the iterator error first: a query failure or cancellation ends iteration. `Match.Err` means no verdict for this note; `Match.RankErr` means incomplete ranking. Breaking early can skip undecided notes. Only a successful, empty `FindRelated` iteration means none of the checked candidates was related or undecided.

## Using it

For a PostgreSQL installation **before its first index promotion** (writer generation 0):

```go
var (
	texts = postgresql.Texts(conn)
	index = postgresql.IndexStore(conn)
	queue = postgresql.Queue(conn)
)
// call Migrate on each of the three at startup

llm := &omlx.LLM{BaseURL: url, Model: chatModel, EmbeddingModel: embeddingModel, DecisionModel: decisionModel}
engine := search.Engine{
	LLM:      llm,
	Texts:    texts,
	Index:    &inmemory.Index{Store: index},
	Queue:    queue,
	Assessor: llm, // makes the lookups fast
	Ranker:   llm, // orders them
}

go engine.BackgroundJob(ctx) // in an application, run it with tasker.Main

if err := engine.Add(ctx, search.Text{ID: "runbook-42", Data: markdown}); err != nil {
	return err
}

// Later, after background processing. Handle errors before inspecting Nothing or Coverage.
solutions, err := engine.LookupByRelevance(ctx, search.Text{Data: goal}, 3)
if err != nil {
	return err
}
related, err := engine.LookupRelated(ctx, search.Text{Data: conversation})
if err != nil {
	return err
}
```

For a runnable example see [examples/service](../examples/service/main.go) and [integration](integration.md).

**After a PostgreSQL switch**, verify the intended writer ID, model and dimensions against `index.ActiveGeneration(ctx)`. Pass `index.ForGeneration(id)` to the cached or streaming index for every writer, including workers and removals. Never let an old process adopt a new ID blindly. Reads follow the active index. Rollback also requires a fresh writer ID. See [the hand-off](index-generations.md#switch-and-hand-off-writers).

## Parts

| Package | Holds |
|---|---|
| `search` (module root) | `Engine`, `Catalogue`, `Trainer`, and the role interfaces |
| `contracts` | the behaviour every supplier of a role interface must pass |
| `adapter/postgresql` | documents, processing states, queue, catalogue and index generations, with optional streaming search |
| `adapter/inmemory` | the index (exact vector scan and BM25) and fake models |
| `adapter/filestore` | cached or disk-scanned index and catalogue records as files |
| `adapter/markdowndir` | a directory of Markdown files as documents |
| `adapter/omlx` | the models of an oMLX server |
| `adapter/searchcli` | the command line |

**Storage.** The cached index above holds the vectors and BM25 postings in each process. A warm PostgreSQL lookup refreshes once across segments, fetching changes in batches when several IDs changed. It's a live view, not a snapshot. Run lookups outside transactions. `postgresql.Texts` also [batches source reads](batch-reads.md), with fresh revision checks after model work.

If the index won't fit, use `postgresql.StreamingIndex(index)` or `filestore.DiskIndex(dir)` directly. These [exact scans](disk-index.md) trade repeated reads and decoding for less resident memory, without cutting candidates, evidence or judging.

**Models.** A chat model analyses and labels, an embedding model turns text into vectors, and a decision model (such as `d3-turbo`) checks, judges and ranks. With a local server, documents don't leave the machine.

**Organising documents** is also built: domains, areas and topics with your approval of new tags, a classifier per tag, and relations between documents (written links and similar ones). The search channels for tags and metadata, following links, and splitting by topic in `Find` are experimental and off by default.

## Command line

The command line works on a directory of Markdown files. Put flags before the input text. Add `--disk` to any command to scan the same `<data>/index/` files instead of loading them into memory. Omit it next time to switch back. No conversion or backfill is needed. `--data` defaults to `<notes>/.llmate`.

```sh
export OMLX_URL=http://127.0.0.1:8000 OMLX_MODEL='<chat model>' OMLX_EMBEDDING_MODEL='<embedding model>'
go run ./cmd/llmate-search index --notes ~/notes
go run ./cmd/llmate-search check --notes ~/notes
go run ./cmd/llmate-search solve --notes ~/notes --top 3 "Calls to the payment provider fail now and then."
```

| Command | Does |
|---|---|
| `index` | indexes new and changed notes, retries incomplete analysis |
| `check` | audits the index against the notes and embedding model; exits nonzero for gaps |
| `process` | indexes, labels and classifies them |
| `solve`, `recall` | the two lookups; `--depth 50` checks each full default pool, `--evidence` tries source passages; warnings about partial or capped pools go to stderr |
| `find` | judges whole notes with levels, reasons and quotes; `--top` limits related notes only, `--all` also shows misses and ignores `--top` |
| `search` | ranks candidates without judging them; `--no-ranking` keeps retrieval order |
| `related` | the notes related to a stored note |
| `migrate` | [stages and switches](directory-migrations.md) the file index under the data directory lock; `--disk` applies to both indexes |
| `label`, `propose`, `approve`, `tagged`, and more | the catalogue |

## How good it is

Measured on 2026-12-31 with made-up notes and `d3-turbo`:

| Test | Result |
|---|---|
| 56 tasks among look-alike notes | the right note first for 56 (the search alone: 35) |
| 126 mixed notes, 4 tasks | exactly the related notes, the answer first |
| a task which no note answers | "nothing" |
| a conversation on two subjects | the notes about both |

A lookup took about 10 to 15 s on the development machine. Its model server takes one call at a time, about 5 s for five notes, which is what bounds it.

**Read these as optimistic.** The notes are few and short, and the design was tried on them. What the speed may cost, and isn't measured:

| Shortcut | Risk |
|---|---|
| default checking budget of 10 shared across segments, at least one batch each; a segment can stop early | a related document ranked lower can be missed. Checking every retrieved candidate takes more model calls |
| long documents are read as cards | a detail which the card leaves out is missed |
| one question per document, five per call | more borderline mistakes, with no quotes as evidence |
| only the first place was checked for order | places 2 to N may be ordered less well |

Use [`TestMeasure`](../measuring_test.go) with [local labels](../.todo/mvp/common/test-data.md) to compare lookups with `FindRelated`, not to treat either as ground truth. Hold out document families. Report lost answers and new false offers as well as gains.

- [Lookup experiments](lookup-experiments.md) compare depths, candidate limits, thresholds, evidence, vector-only controls, an absolute usefulness test for tasks and topic inputs for conversations. They don't change the defaults.
- The optional [Markdown channel](markdown-channel.md) adds a list to the same candidate budget. Build its in-memory snapshot from existing entries and sources after processing, and rebuild after changes. It needs no re-embedding.
- [Capacity replays](capacity.md) measure synthetic retrieval, not model accuracy. Resident indexes were tested at 100k notes with 4,096 dimensions and at one million short notes with 16 dimensions. A separate full-width million-note scan ranked all notes together per channel from a generator, without database I/O or a resident index. [PostgreSQL capacity](postgres-capacity.md) measures commits, deletion markers and cache refresh, not end-to-end service limits.

## Still open

- Does a mentioned project or domain bring back all its documents? Now only those which share a topic with the input.
- What is a project: a tag, or a property of a document?
- Which candidate cap, checking depth and topic cutoff work best? Keep the defaults until measurements on your own notes show what improves and what gets worse.

## Tests

```sh
./test.sh        # fakes and recorded model answers
PG=1 ./test.sh   # also PostgreSQL, started with docker compose
LIVE=1 ./test.sh # also the model server of OMLX_URL, which is slow
```

## More

- [Design](design.md): the full design and its reasons
- [Integration](integration.md): wiring it into an application
- [Plan](../PLAN.md): what comes next
- [Research](research): the studies behind the decisions
