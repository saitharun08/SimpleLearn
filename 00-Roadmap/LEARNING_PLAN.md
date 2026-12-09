# AI Backend Engineer — 8-Week Learning Plan

**Owner:** SAI  
**Programme:** Senior Python AI Backend / AI Platform Engineer preparation  
**Start date:** 12 December 2026  
**Target review date:** 5 February 2027  
**Daily commitment:** 3 focused hours  
**Status:** Planned — adjust weekly using assessment evidence

---

## 1. Outcome

Build interview-ready depth in Python, DSA, backend engineering, databases, system design and practical AI engineering while preserving a senior-backend career position.

Target roles:
- Senior Python Backend Engineer
- Senior Backend Engineer — GenAI
- AI Backend Engineer
- AI Platform / AI Application Platform Engineer

The long-term direction is architecture ownership: backend/platform engineering → staff-level platform scope → AI Solutions Architect / AI Architect.

This is an eight-week preparation milestone, not a reason to postpone job searching. Job applications and recruiter conversations run in parallel from the beginning.

## 2. Rules of the programme

1. **Understand before memorising.** Explain the idea in your own words before moving on.
2. **Code independently.** After a guided example, close the reference and reproduce it.
3. **Use production context.** Connect each topic to APIs, workflows, data, reliability or scale.
4. **Assess, don't guess.** A topic is complete only when the weekly assessment demonstrates it.
5. **Keep the scope controlled.** Python + DSA + backend/system design are the core. AI engineering is the differentiator.
6. **Protect the job-search runway.** Apply to suitable permanent-remote roles while learning; do not wait until Week 8.
7. **Keep costs low.** Prefer documentation, free practice platforms and local development tools already available.

## 3. Daily time budget — 180 minutes

| Area | Minutes/day | Focus |
|---|---:|---|
| Python | 45 | Fundamentals, internals, implementation and debugging |
| DSA | 45 | Patterns, timed practice and complexity analysis |
| Backend + databases | 35 | FastAPI, API design, MongoDB/PostgreSQL, testing |
| System design / distributed systems | 25 | Architecture, trade-offs, reliability |
| AI engineering | 20 | LLMs, RAG, tool calling, MCP and evaluation |
| Recall + learning log | 10 | Explain from memory, record gaps and next actions |
| **Total** | **180** | **3 hours** |

Suggested weekly rhythm: six focused study days and one lighter review/rest day. If a day is missed, move the task forward; do not double the next day's workload.

## 4. Eight-week roadmap

### Week 1 — Python foundations and problem-solving reset
**Dates:** 12–18 Dec 2026

- Python: variables, types, expressions, conditionals, loops, functions, arguments, scope and basic debugging.
- Python practice: write small programs without autocomplete; test edge cases.
- DSA: Big-O intuition, arrays, strings, loops, frequency counting and basic hash maps.
- Backend: HTTP request/response, methods, status codes, JSON, REST fundamentals.
- Database: documents vs relational rows; basic CRUD and query filters.
- System design: client → API → service → database request lifecycle.
- AI: map the LLM application landscape; distinguish model, prompt, API and application.

**Deliverable:** `python-foundations/` exercises, 8–10 easy DSA problems, and a one-page HTTP/REST note.

**Gate:** Explain functions, mutable vs immutable values, list/dict operations and basic time complexity; solve two easy array/string problems independently.

### Week 2 — Collections, references and data handling
**Dates:** 19–25 Dec 2026

- Python: list, tuple, dict, set; mutability, identity vs equality, references, slicing, comprehensions and copying.
- DSA: arrays, strings, hash maps/sets, prefix sums and two-sum-style patterns.
- Backend: request validation, Pydantic models, response schemas and error handling in FastAPI.
- Database: MongoDB filters, projections, indexes, sort/limit, aggregation basics; SQL SELECT/JOIN/GROUP BY basics.
- System design: schema design, indexes and read/write patterns.
- AI: tokens, context windows, embeddings at a conceptual level.

**Deliverable:** a tested FastAPI CRUD endpoint with validation and a small MongoDB/SQL query notebook.

**Gate:** Predict aliasing/copy behaviour and solve 3 collection-based problems with stated complexity.

### Week 3 — OOP, exceptions and service structure
**Dates:** 26 Dec 2026–1 Jan 2027

- Python: classes, instance/class attributes, inheritance vs composition, dataclasses, exceptions, modules and packages.
- DSA: sorting basics, binary search, linked lists and stack/queue fundamentals.
- Backend: layered architecture, dependency injection, service/repository separation, configuration and logging.
- Database: transactions, constraints, atomic updates and consistency basics.
- System design: LLD fundamentals, SOLID principles and clean boundaries.
- AI: prompt structure, structured outputs and tool/function calling.

**Deliverable:** a small service with router, service, repository, schemas, tests and clear error responses.

**Gate:** Design a small class model, explain composition vs inheritance and implement binary search without copying.

### Week 4 — Iteration, generators and asynchronous Python
**Dates:** 2–8 Jan 2027

- Python: iterables vs iterators, generators, `yield`, decorators introduction, context managers and resource cleanup.
- DSA: two pointers, sliding window, stack/queue patterns.
- Backend: `async`/`await`, async FastAPI endpoints, blocking vs non-blocking I/O, timeouts.
- Database: connection pooling, pagination and avoiding inefficient query patterns.
- System design: concurrency, backpressure and API latency.
- AI: calling model APIs safely; timeout, retry and response validation.

**Deliverable:** an async API endpoint that calls an external/mock service with timeout, error handling and tests.

**Gate:** Explain the iterator protocol, generator use cases and when async helps; solve 3 pattern problems.

### Week 5 — Python internals and distributed systems
**Dates:** 9–15 Jan 2027

- Python: object lifetime, references, garbage collection, GIL, threading vs multiprocessing vs asyncio.
- DSA: recursion, binary search variations, trees introduction.
- Backend: caching, idempotency, retries, rate limiting and background tasks.
- Database: index trade-offs, query plans, transaction boundaries and Redis fundamentals.
- Distributed systems: queues, pub/sub, delivery semantics and Kafka/Confluent fundamentals.
- AI: embeddings, vector search and RAG pipeline components.

**Deliverable:** a design and small implementation of an idempotent API with retry-safe behaviour; document a Kafka event flow.

**Gate:** Choose between threads/processes/asyncio for scenarios; explain at-least-once delivery and idempotency.

### Week 6 — Concurrency, system design and production readiness
**Dates:** 16–22 Jan 2027

- Python: concurrency patterns, synchronization primitives and common race conditions.
- DSA: trees, BFS/DFS and graph representations.
- Backend: authentication/authorization, API security, testing strategy and performance profiling.
- Database: replication, consistency, transactions and MongoDB vs PostgreSQL trade-offs.
- System design: requirements, capacity assumptions, components, data flow, failure modes and trade-offs.
- Operations: Docker, GCP/GKE concepts, health checks, metrics, logs and tracing.
- AI: RAG quality, retrieval evaluation and grounding failures.

**Deliverable:** one complete HLD (e.g. document processing or requisition workflow platform) plus observability notes.

**Gate:** Complete a 45-minute system design walkthrough and explain reliability and database choices.

### Week 7 — AI application engineering
**Dates:** 23–29 Jan 2027

- Python/DSA: targeted revision of weak topics; mixed medium problems.
- Backend: robust AI service boundary, async model calls, streaming basics and cost/latency tracking.
- AI: RAG end-to-end, chunking, embedding selection, retrieval, reranking concepts, citations/grounding, tool calling, MCP and LangGraph fundamentals.
- AI quality: evaluation datasets, correctness checks, prompt/version management and guardrails.
- System design: AI platform architecture, model provider abstraction, fallback and observability.
- Interview: project deep dive and behavioural stories.

**Deliverable:** a small RAG or tool-using assistant project with README, tests, evaluation examples and architecture diagram.

**Gate:** Explain the complete request path and failure modes; demonstrate evaluation beyond “it seems to work.”

### Week 8 — Consolidation and interview simulation
**Dates:** 30 Jan–5 Feb 2027

- Python: revise weak areas; explain core internals clearly.
- DSA: timed mixed set; revisit failed problems without looking at solutions.
- Backend/database: API design, query performance, testing, transactions and reliability revision.
- System design: two timed HLD mocks and one LLD discussion.
- AI: defend RAG, tool calling, MCP, evaluation, security, latency and cost decisions.
- Interviews: two technical mocks, one project deep dive and one behavioural mock.
- Job search: review pipeline, follow-ups and company-specific preparation.

**Deliverable:** final skills matrix, mock interview notes, project walkthrough and next 30-day plan.

**Gate:** Demonstrate L2 implementation across core topics and L3 explanations for priority topics. Any critical gap becomes the next learning sprint.

## 5. Competency scale

| Level | Evidence |
|---|---|
| L0 — Not started | No learning evidence yet |
| L1 — Understand | Can explain the concept and trace a simple example |
| L2 — Implement | Can implement independently, test and debug common cases |
| L3 — Deep understanding | Can explain internals, complexity, trade-offs and failure modes |
| L4 — Design | Can design a production-grade solution and defend decisions |

Use the level supported by evidence, not confidence alone. Record a link to code, notes or assessment where possible.

## 6. Weekly assessment

At the end of every week, record:
- 10 conceptual questions (target: 8/10 correct, with explanations).
- 5 Python exercises (target: 4/5 independently completed).
- 3 DSA problems (target: 2/3 independently solved and complexity explained).
- 1 backend practical (working code, tests and README).
- 1 system/architecture explanation (clear requirements, design and trade-offs).
- 1 short verbal recap without notes.

If a core gate is missed, schedule targeted revision in the next week. Do not silently mark the topic complete.

## 7. Job-search workstream — parallel, not postponed

Reserve 30–45 minutes on at least four days each week outside the three-hour study block, or use a separate job-search block.

- Maintain a focused resume for senior Python/backend/platform roles with AI engineering exposure.
- Target permanent-remote roles that explicitly allow employment from India.
- Verify remote status, India hiring eligibility, payroll/contract model, benefits and any office-attendance requirement before investing heavily in an interview process.
- Track each application, recruiter, stage, follow-up date and preparation notes in the job-search tracker.
- Aim for quality and fit rather than mass applications; adapt weekly based on response rates.

## 8. Project portfolio

Build one coherent project rather than several disconnected demos:

**AI-enabled Knowledge / Workflow API**
- FastAPI service with clean router/service/repository boundaries.
- Authentication, request validation, structured errors and tests.
- MongoDB or PostgreSQL persistence; explain the choice.
- RAG ingestion and retrieval with an evaluation set.
- Tool calling or MCP integration with explicit permissions and safe failure handling.
- Docker-based local setup.
- Structured logs, metrics/tracing concepts, timeouts, retries and cost/latency notes.
- Architecture diagram, API examples, trade-off notes and a clear README.

Use synthetic or public data only. Do not place employer/client data, credentials or confidential code in the learning repository.

## 9. Review checkpoints

- **18 Dec:** Week 1 gate
- **25 Dec:** Week 2 gate
- **1 Jan:** Week 3 gate
- **8 Jan:** Week 4 gate
- **15 Jan:** Week 5 gate
- **22 Jan:** Week 6 gate
- **29 Jan:** Week 7 gate
- **5 Feb:** Final review and next-sprint decision

At each checkpoint, update the tracker and revise the following week's scope based on actual results.
