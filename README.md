# chuks_rag

Typed **Retrieval-Augmented Generation** engine for Chuks. End-to-end pipeline: chunking → embedding → retrieval → reranking → generation — with compile-time type safety, caching, streaming, batch queries, and multi-turn conversation.

The compiler verifies the entire RAG pipeline at compile time.

## Install

```bash
chuks install @chuks/rag
```

## Quick Start

```chuks
import { rag } from "pkg/@chuks/rag"
import { ai } from "pkg/@chuks/ai"
import { embed } from "pkg/@chuks/embed"
import { vector } from "pkg/@chuks/vector"
import { dotenv } from "std/dotenv"

dotenv.load()

// 1. Create components
var llm = ai.openai("gpt-4o", { apiKey: dotenv.get("OPENAI_API_KEY", "") })
var store = vector.create({ dimensions: 1536, metric: "cosine" })

// 2. Create RAG engine
var engine = rag.create({
    embed:       embed,
    embedModel:  "text-embedding-3-small",
    vectorStore: store,
    generate:    llm,
    topK:        5,
    chunkSize:   512,
    chunkOverlap: 64,
})

// 3. Index documents
await engine.index({ id: "doc1", content: "Chuks is a compiled programming language.", source: "docs" })
await engine.index({ id: "doc2", content: "Chuks supports AOT and VM execution.", source: "docs" })

// 4. Query
var response = await engine.query("What is Chuks?", null)
println(response.answer)
println(response.sources)
println(response.tokens)
```

## API Reference

### `rag.create(config)` → `RAGEngine`

Create a RAG engine.

| Config Key       | Type   | Default    | Description                                                 |
| ---------------- | ------ | ---------- | ----------------------------------------------------------- |
| `embed`          | any    | null       | Embed client (`chuks_embed` singleton or `chuks_ai` client) |
| `embedModel`     | string | ""         | Model name for embedding (e.g., `"text-embedding-3-small"`) |
| `vectorStore`    | any    | null       | `chuks_vector` VectorStore instance                         |
| `generate`       | any    | null       | LLM client with `.complete()` and `.stream()`               |
| `retrieve`       | fn     | null       | Custom retrieval function: `(vector, config) => []any`      |
| `rerank`         | any    | null       | Reranking client (optional)                                 |
| `topK`           | int    | 5          | Chunks to retrieve per query                                |
| `scoreThreshold` | float  | 0.0        | Minimum similarity score                                    |
| `chunkSize`      | int    | 512        | Max characters per text chunk                               |
| `chunkOverlap`   | int    | 64         | Overlap between consecutive chunks                          |
| `maxTokens`      | int    | 1024       | Max tokens per LLM response                                 |
| `temperature`    | float  | 0.1        | LLM temperature                                             |
| `citeSources`    | bool   | true       | Include sources in response                                 |
| `systemPrompt`   | string | (built-in) | Prompt template with `{context}` and `{query}` placeholders |
| `cache`          | object | disabled   | `{ enabled: bool, ttl: int, maxSize: int }`                 |
| `onRetrieve`     | fn     | null       | Callback after retrieval: `(chunks) => void`                |
| `onGenerate`     | fn     | null       | Callback after generation: `(response) => void`             |
| `onError`        | fn     | null       | Callback on error: `(stage, error) => void`                 |

### `rag.chunk(text, chunkSize, overlap)` → `[]string`

Utility to split text into overlapping chunks manually.

---

### RAGEngine Methods

#### Query & Generation

**`engine.query(question, overrides?)`** → `{ answer, sources, tokens }`

Full RAG pipeline: embed → retrieve → generate.

```chuks
var response = await engine.query("What is Chuks?", null)
println(response.answer)   // "Chuks is a compiled programming language..."
println(response.sources)  // [{id, score, metadata}, ...]
println(response.tokens)   // 142
```

Per-call overrides:

```chuks
var response = await engine.query("Explain AOT", {
    topK: 10,
    maxTokens: 2048,
    temperature: 0.3,
})
```

**`engine.stream(question, ch, overrides?)`** → streams tokens via channel

```chuks
import { channel } from "std/channel"

var ch = channel.create(100)
spawn engine.stream("What is Chuks?", ch, null)

var token = channel.receive(ch)
while (token != null) {
    print(token)
    token = channel.receive(ch)
}
```

**`engine.batch(queries)`** → `[]{ answer, sources, tokens }`

Parallel queries across CPU cores. Results returned in input order.

```chuks
var responses = await engine.batch(["What is AOT?", "What is the VM?", "How fast is Chuks?"])
var i: int = 0
while (i < responses.length) {
    println(responses[i].answer)
    i = i + 1
}
```

#### Indexing

**`engine.index(doc)`** — Index a single document (chunks + embeds + stores).

```chuks
await engine.index({
    id: "readme",
    content: "Chuks is a compiled language with AOT and VM execution modes.",
    source: "README.md",
    title: "Introduction",
    author: "Chuks Team",
})
```

**`engine.indexMany(documents, config?)`** — Index multiple documents with progress.

```chuks
var docs = [
    { id: "d1", content: "First document..." },
    { id: "d2", content: "Second document..." },
    { id: "d3", content: "Third document..." },
]

await engine.indexMany(docs, {
    onProgress: function(done: int, total: int): void {
        println("Indexed " + toString(done) + "/" + toString(total))
    },
})
```

**`engine.delete(docId)`** — Delete a document and all its chunks.

**`engine.deleteMany(docIds)`** — Delete multiple documents.

**`engine.update(doc)`** — Delete and re-index (atomic update).

#### Retrieval Only (No LLM)

**`engine.retrieve(question, overrides?)`** → `[]{ id, score, metadata }`

Search without generation.

```chuks
var chunks = await engine.retrieve("Chuks performance", { topK: 10 })
var i: int = 0
while (i < chunks.length) {
    println(chunks[i].metadata.content)
    i = i + 1
}
```

**`engine.retrieveByVector(vector, overrides?)`** → `[]{ id, score, metadata }`

Search with a pre-computed embedding vector.

#### Multi-Turn Conversation

**`engine.chat()`** → `ChatSession`

Create a conversation session with memory.

```chuks
var session = engine.chat()

var r1 = await session.ask("What is Chuks?", null)
println(r1.answer)

// Follow-up — session remembers prior exchange
var r2 = await session.ask("How fast is it compared to Go?", null)
println(r2.answer)

// View history
var history = session.history()
println(history.length)  // 2

// Reset conversation
session.reset()
```

#### Utilities

**`engine.stats()`** → `{ totalQueries, cacheHitRate, cacheHits, cacheSize, avgLatencyMs, totalTokensUsed, documentsIndexed }`

**`engine.health()`** → `{ embed, vector, llm }` (each `"ok"` or `"not configured"`)

**`engine.clearCache()`** — Clear the query cache.

**`engine.close()`** — Clean up resources.

## Caching

Enable caching to avoid re-embedding and re-generating for repeated queries:

```chuks
var engine = rag.create({
    embed: embed,
    vectorStore: store,
    generate: llm,
    cache: {
        enabled: true,
        ttl: 3600,        // 1 hour
        maxSize: 1000,    // max cached responses
    },
})

// First call: full pipeline
var r1 = await engine.query("What is Chuks?", null)

// Second call: served from cache
var r2 = await engine.query("What is Chuks?", null)

// Check stats
var st = engine.stats()
println(st.cacheHits)    // 1
println(st.cacheHitRate) // 50
```

## Callbacks

Monitor the pipeline with callbacks:

```chuks
var engine = rag.create({
    embed: embed,
    vectorStore: store,
    generate: llm,
    onRetrieve: function(chunks: any): void {
        println("Retrieved " + toString(chunks.length()) + " chunks")
    },
    onGenerate: function(response: any): void {
        println("Generated " + toString(response.tokens) + " tokens")
    },
    onError: function(stage: string, err: any): void {
        println("Error in " + stage + ": " + toString(err))
    },
})
```

## Full RAG Server Example

```chuks
import { http } from "std/http"
import { json } from "std/json"
import { dotenv } from "std/dotenv"
import { ai } from "pkg/@chuks/ai"
import { embed } from "pkg/@chuks/embed"
import { vector } from "pkg/@chuks/vector"
import { rag } from "pkg/@chuks/rag"

dotenv.load()

var apiKey: string = dotenv.get("OPENAI_API_KEY", "")
var llm = ai.openai("gpt-4o", { apiKey: apiKey })
var store = vector.create({ dimensions: 1536, metric: "cosine" })

var engine = rag.create({
    embed:       embed,
    embedModel:  "text-embedding-3-small",
    vectorStore: store,
    generate:    llm,
    topK:        5,
    chunkSize:   512,
    chunkOverlap: 64,
    cache:       { enabled: true, ttl: 3600, maxSize: 500 },
})

// POST /index — Add a document
http.post("/index", async function(req: any, res: any): Task<void> {
    var body: any = json.parse(req.body)
    await engine.index(body)
    res.json({ "status": "indexed", "id": body.id })
})

// POST /query — Ask a question
http.post("/query", async function(req: any, res: any): Task<void> {
    var body: any = json.parse(req.body)
    var response: any = await engine.query(body.question, null)
    res.json(response)
})

// GET /stats
http.get("/stats", function(req: any, res: any): void {
    res.json(engine.stats())
})

// GET /health
http.get("/health", async function(req: any, res: any): Task<void> {
    var h: any = await engine.health()
    res.json(h)
})

http.listen(8080)
println("RAG server running on :8080")
```

## Custom Retrieval

Bring your own retrieval function (e.g., Pinecone, Qdrant, Weaviate):

```chuks
var engine = rag.create({
    embed: embed,
    embedModel: "text-embedding-3-small",
    generate: llm,
    retrieve: async function(queryVector: any, config: any): Task<[]any> {
        // Call external vector DB
        var results = await myVectorDB.query(queryVector, config.topK)
        return results
    },
})
```

## Custom System Prompt

```chuks
var engine = rag.create({
    embed: embed,
    vectorStore: store,
    generate: llm,
    systemPrompt: "You are a Chuks programming expert. Answer questions using only the context below. Be concise.\n\nContext:\n{context}",
})
```

## Architecture

```
Question
   │
   ▼
┌──────────┐    ┌───────────┐    ┌──────────┐    ┌────────────┐
│ Chunking │───▶│ Embedding │───▶│ Retrieval│───▶│ Generation │
│ (text)   │    │ (vector)  │    │ (search) │    │   (LLM)    │
└──────────┘    └───────────┘    └──────────┘    └────────────┘
                                                       │
                                                       ▼
                                                   Response
                                              { answer, sources,tokens }
```

## License

MIT
