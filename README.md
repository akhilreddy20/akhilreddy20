### Hi, I'm Akhil Reddy 👋

Software Engineer based in Hyderabad, India. I like the parts of systems that have to stay correct when things go wrong: retries, idempotency, concurrent updates and access control.

**Featured work**

- **[Blinkut Flash Sale](https://github.com/akhilreddy20/Blinkut-hackthon)**: zero-oversell inventory for festival-style ticket spikes. Six TypeScript services (gateway, catalog, inventory, checkout, payments, notifications) talk over Redpanda through a transactional outbox, with a dead-letter topic and replay. A waiting room, rate limits, load shedding and circuit breakers protect the hot path. A race test fires 500 concurrent reservations at 100 units of stock, and a chaos test kills consumers mid-sale. Load-tested on a 2 vCPU server: it holds 100 arrivals/s with zero oversell, and the report shows where it breaks. Prometheus, Loki and Grafana dashboards, plus a read-only MCP server for incident questions. NestJS · PostgreSQL · Redis · Redpanda · React · Docker · GitHub Actions
- **[DocuMind](https://github.com/akhilreddy20/Docmind)** ([live demo](https://documind-web-5vdb.onrender.com)): RAG assistant that answers questions over your own documents with streamed, cited answers. Hybrid retrieval (pgvector HNSW plus BM25 computed in SQL, merged with Reciprocal Rank Fusion), ingestion on horizontally scalable BullMQ workers, exact and semantic answer caches with per-user invalidation, and per-user token-bucket rate limits in an atomic Redis Lua script. Runs fully offline with a mock LLM for CI and demos. Next.js 15 · NestJS · PostgreSQL + pgvector · Redis · BullMQ · Docker
- **[eventually-consistent-form](https://github.com/akhilreddy20/eventually-consistent-form)**: exactly-once form submission over an unreliable network. Idempotency keys with in-flight de-duplication (a 50-concurrent-request test asserts a single record), retries with exponential backoff and full jitter, request fingerprinting (422 on key reuse), and a written trade-off analysis. Express · React · node:test · GitHub Actions · Docker

**Also:** [realtime-chat-backend](https://github.com/akhilreddy20/realtime-chat-backend) (Socket.IO chat with idempotent sends, read receipts and presence) · [CareDesk](https://github.com/akhilreddy20/caredesk) (family records from Google Drive and Gmail, with local OCR and human review) · [lightweight-feedback-system](https://github.com/akhilreddy20/lightweight-feedback-system) (FastAPI + MongoDB, role-based access)

**Tech:** TypeScript · Node.js (NestJS, Express) · React · Next.js · React Native · PostgreSQL · MongoDB · Redis · Kafka / Redpanda · Docker · GitHub Actions

[LinkedIn](https://linkedin.com/in/akhilreddy20) · [Portfolio](https://akhil-portfolio-three-mu.vercel.app/) · [X](https://twitter.com/Akhilreddy1817)
