# News Digest RAG Agent – Minimal Project Spec (Based on `qa-bot-langchain`)

## 1. Project Overview

We are building a **News Digest RAG Service**, API-first, using **Node.js + TypeScript + Express + LangChain + MongoDB**, taking **`qa-bot-langchain`** as the reference project.

The system must:

- Use a **web loader** (Cheerio / HTML loader) to fetch news from **10–12 configured URLs** (news sites or sections).
- **Ingest** articles into MongoDB:
  - Clean and chunk article text.
  - Generate **vector embeddings** for each chunk (same provider as `qa-bot-langchain`).
  - Create a **text/BM25 index** on the text.
- Provide one main **RAG query**:
  - “Give me a digest of today’s news”
  - “Give me news about Chennai in the last 3 days”
  - “Summarise AI-related news from yesterday”
- Return a **digest-style summary** (top headlines + short summaries + sources).

This is **API-only**. No UI is required.

---

## 2. Minimal Feature Set (MVP)

For this learner project, the **MVP is enough**:

1. **Ingestion**
   - Hard-coded list of 3–5 news URLs to start (can grow to 10–12).
   - Web loader to fetch HTML.
   - Extract:
     - Title
     - Main article content
     - Published date (or fallback to fetched date)
   - Chunk text, embed with LangChain.
   - Store in MongoDB with metadata.

2. **Query**
   - One endpoint that:
     - Accepts `query`, optional `date`/`fromDate`/`toDate`, `location`.
     - Does **at least vector search** with date filter.
     - If they are comfortable: add **hybrid** (text search + vector).

3. **Digest**
   - Use the LLM (same as `qa-bot-langchain`) to create a short news digest:
     - Overall summary paragraph.
     - Bullet list of items: headline, 2–3 lines, date, source.

4. **Health**
   - A simple health check endpoint.

That’s it. Everything else is optional.

---

## 3. Folder Structure (Keep It Clean, Similar to `qa-bot-langchain`)

Keep the structure, but only implement what is needed for MVP.

```text
news-rag/
├─ .env
├─ config/
│  ├─ default.ts
│  ├─ development.ts
│  └─ production.ts
└─ src/
   ├─ core/
   │  ├─ app.ts
   │  ├─ server.ts
   │  ├─ env.ts
   │  ├─ config.ts
   │  └─ middlewares/
   │     ├─ errorHandler.ts
   │     └─ requestLogger.ts
   │
   ├─ api/
   │  ├─ routes/
   │  │  ├─ index.ts
   │  │  ├─ ingestion.routes.ts
   │  │  ├─ news.routes.ts
   │  │  └─ health.routes.ts
   │  ├─ controllers/
   │  │  ├─ ingestion.controller.ts
   │  │  ├─ news.controller.ts
   │  │  └─ health.controller.ts
   │  ├─ dto/
   │  │  ├─ ingestion.dto.ts
   │  │  └─ news.dto.ts
   │  └─ validators/
   │     ├─ ingestion.validator.ts
   │     └─ news.validator.ts
   │
   ├─ domain/
   │  ├─ models/
   │  │  ├─ Article.ts
   │  │  ├─ ArticleChunk.ts
   │  │  └─ QueryFilters.ts
   │  └─ repositories/
   │     ├─ ArticleRepository.ts
   │     └─ SourceConfigRepository.ts
   │
   ├─ application/
   │  ├─ ingestion/
   │  │  └─ run-ingestion.usecase.ts
   │  ├─ retrieval/
   │  │  └─ vector-search.usecase.ts
   │  └─ digest/
   │     └─ generate-digest.usecase.ts
   │
   ├─ infrastructure/
   │  ├─ persistence/
   │  │  ├─ mongo-client.ts
   │  │  └─ mongo-article.repository.ts
   │  ├─ loaders/
   │  │  └─ CheerioWebLoader.ts
   │  ├─ llm/
   │  │  ├─ embeddings/
   │  │  │  └─ LangChainEmbeddingClient.ts
   │  │  └─ chat/
   │  │     └─ LangChainLlmClient.ts
   │  └─ logging/
   │     └─ logger.ts
   │
   └─ utils/
      ├─ chunk-text.ts
      └─ normalize-html.ts
```

They don’t have to populate every folder; they should implement only what is necessary to get a **working ingestion + query**.

---

## 4. Required APIs (Just Three Blocks)

### 4.1 Ingestion API

**`POST /ingestion/run`**

- Purpose: Run one ingestion pass over all configured sources.
- Request (simple):

```json
{
  "maxArticlesPerSource": 5
}
```

- Response (example):

```json
{
  "totalSources": 3,
  "articlesFetched": 12,
  "newArticlesInserted": 10,
  "articlesUpdated": 2
}
```

### 4.2 News Query API

**`POST /news/query`**

- Purpose: Ask for a news digest with optional filters.
- Request:

```json
{
  "query": "Give me today's Chennai news",
  "date": "2025-12-01",
  "location": "Chennai",
  "maxItems": 5
}
```

- Response:

```json
{
  "query": "Give me today's Chennai news",
  "summary": "High-level summary...",
  "items": [
    {
      "headline": "Chennai sees heavy rainfall...",
      "summary": "2–3 lines about the article...",
      "publishedAt": "2025-12-01T05:30:00Z",
      "sourceDomain": "example.com",
      "sourceUrl": "https://example.com/article-1"
    }
  ],
  "usedSourcesCount": 2,
  "llmModel": "your-model-name"
}
```

### 4.3 Health API

**`GET /health`**

- Very simple: `{ "status": "ok" }` (and optionally Mongo status).

---

## 5. Minimal Phased Plan (For Learners + Copilot)

### Phase 1 – Bootstrap from `qa-bot-langchain` (Setup)

**Goal:** Get an Express + Mongo + LangChain skeleton running.

Steps:

1. Create a new folder `news-rag/`.
2. Copy the **core setup patterns** from `qa-bot-langchain`:
   - env loading
   - config
   - Express app + server
   - logger
   - Mongo connection helper
3. Implement:
   - `src/core/app.ts`, `server.ts`, `env.ts`, `config.ts`.
   - `src/infrastructure/logging/logger.ts`.
   - `src/infrastructure/persistence/mongo-client.ts`.
4. Add a **dummy** `GET /health` route that returns `{ status: "ok" }`.

**Exit criteria:**  
`npm run dev` (or equivalent) starts the server and `/health` responds.

---

### Phase 2 – Domain Models + Mongo Repositories

**Goal:** Represent articles and chunks, and be able to store them.

1. In `domain/models`:
   - `Article` interface:
     - `id?`
     - `sourceDomain`
     - `sourceUrl`
     - `headline`
     - `rawContent`
     - `publishedAt`
     - `fetchedAt`
     - `locationHints?: string[]`
     - `topicTags?: string[]`
   - `ArticleChunk` interface:
     - `id?`
     - `articleId`
     - `text`
     - `embedding: number[]`
     - `metadata` (source, url, headline, publishedAt, etc.).
   - `QueryFilters`:
     - `date?: Date`
     - `fromDate?: Date`
     - `toDate?: Date`
     - `location?: string`
2. In `domain/repositories`:
   - `ArticleRepository` interface with minimal methods:
     - `saveArticleWithChunks(article, chunks)`
     - `findChunksByFiltersAndVector(queryEmbedding, filters, limit)`
3. In `infrastructure/persistence/mongo-article.repository.ts`:
   - Implement `ArticleRepository` using MongoDB.
   - Use one collection (e.g., `news_articles`) that stores article and chunks together or separate collections (either is fine – keep it simple).
   - Add a **text index** on `headline` and `rawContent` (later you can add BM25/Atlas if needed).

**Exit criteria:**  
You can call `saveArticleWithChunks` in a small script and verify data appears in Mongo.

---

### Phase 3 – Ingestion Flow (End-to-End)

**Goal:** Fetch real webpages, extract text, embed, store.

1. `infrastructure/loaders/CheerioWebLoader.ts`
   - Use `axios` (or existing HTTP client from `qa-bot-langchain`) to fetch HTML.
   - Implement:
     - `loadHtml(url: string): Promise<string>`
     - `extractArticle(html: string): { headline: string; content: string; publishedAt?: Date }`
   - For MVP: simple selector logic is enough (e.g., pick main `<article>` or `<div class="content">`).

2. `utils/normalize-html.ts`
   - Remove scripts, styles, nav/footer sections.
3. `utils/chunk-text.ts`
   - Split text into chunks (e.g., 500–1000 characters each).

4. `infrastructure/llm/embeddings/LangChainEmbeddingClient.ts`
   - Wrap whatever embedding you already use in `qa-bot-langchain`.
   - `embedText(text: string): Promise<number[]>`

5. `application/ingestion/run-ingestion.usecase.ts`
   - Hard-code a small array of URLs initially in the code or config file.
   - For each URL:
     - Fetch HTML via `CheerioWebLoader`.
     - Normalize HTML and extract headline, content, publishedAt.
     - Chunk content.
     - For each chunk, generate embedding.
     - Call `ArticleRepository.saveArticleWithChunks(...)`.
   - Return summary counts.

6. `api` layer:
   - `ingestion.dto.ts`, `ingestion.validator.ts`, `ingestion.controller.ts`, `ingestion.routes.ts`.
   - Implement `POST /ingestion/run` that triggers the use case.

**Exit criteria:**  
A single `POST /ingestion/run` populates Mongo with **real** news data for at least 2–3 URLs.

---

### Phase 4 – Query + RAG Digest (Minimal)

**Goal:** Ask for a digest and get a working response.

1. `application/retrieval/vector-search.usecase.ts`
   - Input:
     - `query: string`
     - `filters: QueryFilters`
   - Steps:
     - Use `LangChainEmbeddingClient` to embed `query`.
     - Call `ArticleRepository.findChunksByFiltersAndVector(...)` to get top N chunks.
       - For MVP: vector search only is OK.
       - If you are comfortable, add text filter by date and location.
   - Returns a list of `ArticleChunk`.

2. `infrastructure/llm/chat/LangChainLlmClient.ts`
   - Wrap the chat model used in `qa-bot-langchain`.
   - `generateDigest(prompt: string): Promise<string>`

3. `application/digest/generate-digest.usecase.ts`
   - Input:
     - `query: string`
     - `filters: QueryFilters`
   - Steps:
     - Call `vector-search.usecase.ts` to get chunks.
     - Build a prompt:
       - System: “You are a news digest assistant. Summarise the news based on the provided context. Group related items, mention date and source.”
       - User: original query.
       - Context: concatenated chunk texts with their headlines and source.
     - Call `LangChainLlmClient.generateDigest()`.
     - Parse/shape into:
       - `summary`
       - `items[]` (simple mapping is enough – even if items are not perfectly structured).

4. API layer:
   - `news.dto.ts`, `news.validator.ts`, `news.controller.ts`, `news.routes.ts`.
   - `POST /news/query`:
     - Accept `query`, optional `date`, `fromDate`, `toDate`, `location`, `maxItems`.
     - Build `QueryFilters` object.
     - Call `generate-digest.usecase.ts`.
     - Return `summary` and `items`.

**Exit criteria:**  
After ingestion, `POST /news/query` returns a **real digest** using stored articles.

---

### Phase 5 – Small Improvements (Optional)

Only if you have time:

- Add `GET /ingestion/sources` to list which URLs are configured.
- Make URLs configurable via a JSON file or `.env` instead of hard-coding.
- Add basic unit tests for:
  - `chunk-text.ts`
  - `normalize-html.ts`
  - `vector-search.usecase.ts` (with mocked repository).

---

## 6. Copilot Behaviour (for Learners)

When using Copilot side-chat:

- Always:
  - Tell Copilot: “We are working on the `news-rag` project based on `qa-bot-langchain`. Follow this spec.”
  - Mention which **phase** and **file** you are currently working on.
  - Ask: “Generate only the code for `<file-path>` according to the spec.”
- Never:
  - Let Copilot create random folders.
  - Let Copilot mix controller logic with Mongo/LLM calls.
  - Put LangChain or Mongo code inside `domain` or `application` folders.
