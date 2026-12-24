# Hi, I'm Sarthak Bansal

<h3 align="center">Backend Engineer · Distributed Systems · AI Engineering</h3>

<p align="center">
  Final-year student at <b>Thapar Institute of Engineering and Technology, Patiala</b> (graduating 2027).<br />
  I build backend systems and <b>measure them</b>: load tests, failure drills and written reports, not just demos.<br />
  <b>Looking for:</b> full-time roles and 6-month paid internships in backend or AI engineering.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sarthak-bansal-a25647280">LinkedIn</a>
  &nbsp;|&nbsp;
  <a href="https://leetcode.com/u/sarthakbansal2023/">LeetCode</a>
  &nbsp;|&nbsp;
  <a href="mailto:sarthakbansal2023@gmail.com">Email</a>
</p>

---

## Featured Projects

### ⚡ [Real-Time Auction Backend](https://github.com/sarthak572/realtime-auction-backend)
**Node.js · TypeScript · Fastify · PostgreSQL · Redis · WebSockets · nginx · Prometheus · Grafana · k6**

A live-bidding backend designed so that one very popular auction doesn't turn into a database lock queue.

- **Write-behind bid path:** an atomic Redis Lua script decides each bid (rules, sequence number, live event) in one step; a separate flusher saves bids to PostgreSQL in batches with idempotent SQL. No database on the request path.
- **Correct under failure:** in a drill that killed the flusher and the Redis state store mid-traffic, **7,637 acknowledged bids → 7,637 saved, 0 lost, 0 duplicated, 0 sequence gaps**. When Redis is down, bids fail closed (503) instead of creating a second source of truth.
- **Idempotency keys** checked inside the same atomic script: 20 simultaneous copies of one request produce exactly one bid.
- **Real-time:** WebSocket rooms over Redis pub/sub across two API instances behind nginx, with gapless per-auction sequence numbers so clients can detect missed events and replay them.
- **Measured with k6** (single laptop, raw results and written reports in the repo):

| Measure | Result |
|---|---|
| One hot auction at 1,000 req/s | 0% failed, median 2.9 ms |
| Throughput at saturation (one instance) | ~3,445 req/s (+34% after profiling-driven fixes) |
| Median bid latency at ~1,800 req/s | 1.6 ms |
| WebSockets | 5,000 concurrent sockets, 100% delivery |
| Cached reads | 98.7% hit ratio |

### 🔎 [RAG From Scratch: Hybrid Search + Reranking](https://github.com/sarthak572/RAG)
**Python · Gemini embeddings · BM25 · Reciprocal Rank Fusion · cross-encoder reranking**

A retrieval-augmented generation system built stage by stage **without LangChain, LlamaIndex or a vector database**, to understand what each layer actually does.

- **Hybrid retrieval:** a from-scratch BM25 keyword index fused with vector search using Reciprocal Rank Fusion. BM25 catches exact terms (e.g. an acronym like "SSTF") that embeddings blur; vectors catch paraphrases with no shared words.
- **Cross-encoder reranking** (local `ms-marco-MiniLM-L-6-v2`) re-scores the top candidates by reading query and chunk together.
- **Three chunking strategies** (fixed, paragraph, recursive), switchable from config.
- **Evaluation harness written from scratch:** Recall@K, Precision@K, MRR and nDCG@K on a hand-written 24-question dataset, including questions with no answer, so every retrieval change is compared with numbers.
- Answers cite their source sections; a debug mode prints every intermediate value (scores, prompt, tokens, latency).
- Includes the same pipeline rebuilt with LangChain, annotated with what each framework call hides.

### 🚧 Currently building: TripMind
An AI trip planner with **LangGraph**: parallel city-research agents, a grounding ledger where every recommendation must cite a real data source (OpenStreetMap, Open-Meteo, Wikivoyage), and a constraint solver planned for feasible schedules.

### More projects
- [High-performance ticket booking backend](https://github.com/sarthak572/High-performance-ticket-booking-backend-service): Node.js, TypeScript, PostgreSQL and Redis, with atomic Lua locking to prevent double booking.

---

## Tech Stack

| | |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, Go, Java, C++ |
| **Backend** | Node.js, Fastify, WebSockets, REST APIs |
| **Data** | PostgreSQL, Redis (Lua scripts, streams, pub/sub), MongoDB |
| **AI** | LangGraph, LangChain, RAG (BM25, hybrid search, reranking), Gemini, Groq |
| **Infra & observability** | Docker, nginx, GitHub Actions, Prometheus, Grafana, k6 |
| **Frontend** | React, Tailwind CSS |

---

## Achievements

<p align="center">
  <img width="500" src="https://leetcard.jacoblin.cool/sarthakbansal2023?theme=dark&font=JetBrains%20Mono&ext=contest" alt="LeetCode profile card" />
</p>

- Solved **800+ DSA problems** on LeetCode (316 Easy, 463 Medium, 30 Hard).
- LeetCode contest rating **1717+** across 14 contests, in the **top 13%** of participants.

---

## Education

**Thapar Institute of Engineering and Technology, Patiala**<br />
Final year (8th semester) · Graduating 2027
