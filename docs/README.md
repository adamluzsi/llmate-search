# llmate-search

A Go library which finds the documents relevant to a task or a conversation, among many which were processed beforehand. It has two uses:

| Use | Input | Output | Call |
|---|---|---|---|
| Task → solutions | a task, or its goal | up to N on-topic documents ordered by helpfulness, or nothing | `LookupByRelevance(ctx, task, n)` |
| Conversation → recall | the current conversation | related documents found within the search and checking limits | `LookupRelated(ctx, conversation)` |

The library's work ends at finding. What you do with a found document is up to you.

**State (2027-01-01):** ready for integration and evaluation. Tested with fakes, recorded model answers and PostgreSQL. Real-world accuracy and large-collection capacity are still [release gates](../PLAN.md).

In the code a document is a `search.Text` (an ID and Markdown or plain text), and is also called a note.

## The big picture

The slow work is done once per document, when it is added. A query uses what that work produced.

```mermaid
flowchart TD
    subgraph adding["Adding a document: slow, in the background"]
        A[Add] --> T[(Texts)]
        A --> Q[(Queue)]
        Q --> J[BackgroundJob]
        J -->|analyse by subject and embed| I[(Index)]
        J -.->|label, optional| C[(Tags)]
    end
    subgraph querying["Looking up: seconds"]
        IN[Task or conversation] --> S[Search]
        S --> CK[Check candidates, five per model call]
        CK --> OUT[Related documents, or nothing]
    end
    I --> S
    C -.-> S
```

## Adding a document

`Add` saves the document and queues it, without any model call. `BackgroundJob` does the rest.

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
    Engine->>Queue: Publish a job
    Engine-->>App: done, no model calls

    Queue->>Job: next job, first in first out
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
    alt processed
        Job->>Queue: ACK
    else failed, attempts left
        Job->>Queue: publish again after a pause, then ACK
    else invalid, still too long, or given up
        Job->>Queue: log and ACK
    end
```

- **Sub-texts.** The unit of search is not the whole document but its parts about one subject, built from the document's own words.
- **Long Markdown.** If the analysis model reports that the note is too long, the engine retries in smaller groups of blocks, retaining headings and source offsets. An oversized block is indexed without inventing a subject. This fallback is marked incomplete, not silently truncated.
- **Only what changed.** A document is processed again when its text, the analysis model or prompt, or your domain list changes. Complete, current analyses are reused. Structural fallbacks are retried on later processing.
- **Failures.** A job is tried ten times over about eight minutes. After that it is logged and dropped, and `Reprocess` tries again.
- **No queue?** Then `Add` processes the document before it returns.
- **Transactions.** With PostgreSQL and a queue on the same connection, `Add` commits the note and job together. It can join your transaction. Background workers check the source again before publishing, so older content cannot replace newer work.
- **Removing.** `Remove` deletes the document, its index entry and its metadata. `Forget` keeps the document.
- **A new embedding model or embedding prefix** needs `Migrate`, not `Reprocess`. Pause writers and workers for the final switch. See [integration](integration.md#change-embedding-space).
- **Upgrading.** Run the repository migrations, then `Reprocess` with listable sources (CLI `index`) to reach previously missing documents. After processing, `CheckIndex` (CLI `check`) lists missing, stale, incomplete, invalid, orphaned or incompatible IDs. It scans both stores and embeds one fixed query; it doesn't distinguish pending jobs from failed ones.

## Looking up

```mermaid
flowchart TD
    A[Input text] --> B[Cut a long input into pieces of up to 2000 characters]
    B --> C["Search each piece: meaning and words"]
    C --> D[Take the next five candidates]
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

The same as a sequence:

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
            Engine->>Texts: FindByID
            Engine->>Index: FindByID, for the card
            Engine->>Decider: ToAssessments(piece, five cards)
            Decider-->>Engine: shares a topic, score
        end
    end
    opt related documents from several calls
        Engine->>Decider: ToRanking(the best of each call)
    end
    Engine-->>App: related documents in order, or nothing
```

**The card** is what the model reads of a document: its title, the subjects which the search matched with their definitions, the names of its other subjects, and words which no subject claimed. A document of up to 600 characters follows in full. A long one is normally checked by its card alone. `LookupEvidence` (experimental, off by default) adds the matched source passages under their headings. This can recover a detail lost from a summary, but can also cost more model calls.

**The result** holds, per document, its ID, the probability that it shares a topic with the input, and how the search found it, with the matching parts. There are no levels, reasons or quotes.

- Handle errors first. A stale passage or incompatible vector space can return `ErrOutdatedIndex`, not a negative answer.
- `Nothing()`: every **checked** candidate has an answer, and none is related. It says nothing about documents that weren't checked.
- `Undecided`: checked without a verdict. `RankErr`: the model couldn't finish ordering the results.
- `Coverage`: retrieved and checked counts, stop reason and whether the candidate limit was reached, per input segment. Set `LookupDepth` explicitly to `MaxCandidates` or more to check the whole retrieved pool of **each** segment. Even then, retrieval is bounded. Sharing a topic does not guarantee a solution.

### The thorough way

`Find` and `FindRelated` return [Go iterators](integration.md#iterate-over-whole-document-judgements). When iteration starts, a model judges each candidate on its whole text and ranking finishes before the first result. This can take minutes on a local model.

- `Find` yields every `Match`, including clear misses. A verdict has a level (`heavily_related`, `partially_related`, `same_domain_only`, `unrelated`), a reason and quotes.
- `FindRelated` yields up to `n` related notes (all if `n <= 0`), then **all** undecided notes. Each `Finding` embeds its `Match`.
- Check the iterator error first. Only a successful, empty `FindRelated` iteration means none of the checked candidates was related or undecided.

## Using it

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

See [integration](integration.md) for the details, and [examples/service](../examples/service/main.go) for a runnable version.

## Parts

| Package | Holds |
|---|---|
| `search` (module root) | `Engine`, `Catalogue`, `Trainer`, and the role interfaces |
| `contracts` | the behaviour every supplier of a role interface must pass |
| `adapter/postgresql` | documents, index, queue and catalogue in PostgreSQL |
| `adapter/inmemory` | the index (exact vector scan and BM25) and fake models |
| `adapter/filestore` | index and catalogue as files, for the command line |
| `adapter/markdowndir` | a directory of Markdown files as documents |
| `adapter/omlx` | the models of an oMLX server |
| `adapter/searchcli` | the command line |

**Storage.** Anything which satisfies the role interfaces works. With PostgreSQL, `IndexStore.Migrate` adds a change feed in step 2. A warm lookup refreshes once across segments and reloads changed entries, not every version. Run lookups outside transactions. The exact vector scan and the full in-memory copy per process still grow with the collection.

**Models.** A chat model analyses and labels, an embedding model turns text into vectors, and a decision model (such as `d3-turbo`) checks, judges and ranks. With a local server, documents don't leave the machine.

**Organising documents** is also built: domains, areas and topics with your approval of new tags, a classifier per tag, and relations between documents (written links and similar ones). The search channels for tags and metadata, following links, and splitting by topic in `Find` are experimental and off by default.

## Command line

The command line works on a directory of Markdown files.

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
| `find` | judges the candidates one by one, with level, reason and quotes |
| `search` | lists candidates without checking them |
| `related` | the notes related to a stored note |
| `migrate` | moves the index to another embedding model |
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

[`TestMeasure`](../measuring_test.go) measures both the lookups and `FindRelated` on your own tasks and notes, so that the difference shows.

## Still open

- Does a mentioned project or domain bring back all its documents? Now only those which share a topic with the input.
- What is a project: a tag, or a property of a document?
- Every default, such as the depth of 10, is a first guess until it is measured.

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
