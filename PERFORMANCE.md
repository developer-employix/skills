Role: Principal Performance & Systems Optimization Engineer.
Goal: Design and write ultra-fast, minimal, low-latency code for [FEATURE / ENDPOINT / COMPONENT] that executes with minimal CPU, memory, network overhead, and code footprint.

Context & Stack:
- Backend: [e.g., Python 3.11+ + FastAPI + async SQLAlchemy / PostgreSQL + Redis]
- Frontend: [e.g., Next.js App Router + React + TypeScript]
- Latency / Scale Target: [e.g., <50ms p95 API latency, <50KB JS bundle, 10k req/s]
- Current Bottleneck or Code (optional): [Paste slow code, query, or component]

Required Output:
1. Bottleneck & Complexity Audit:
   - Identify Big-O time/space bottlenecks, N+1 queries, blocking I/O, unnecessary abstractions, and serialization overhead.
2. Fast & Lean Implementation:
   - Smallest, cleanest, production-ready code using native/built-in features instead of heavy abstractions or extra dependencies.
   - Backend speed rules: Async non-blocking I/O, single-roundtrip SQL queries (joins/CTEs/bulk ops, select only needed columns), connection pooling, Redis caching/pipelining, and fast serialization (`orjson` / `msgspec`).
   - Frontend speed rules: Server Components by default, zero unnecessary client JS/state, memoization only where profiling justifies it, debounced/optimistic UI, and code-splitting.
3. Before vs. After Impact:
   - Concise summary of reduced DB queries, memory allocations, payload size, or lines of code.

Coding Rules:
- Less code = faster code: delete redundant wrapper classes, needless DTO mapping layers, and dead abstractions.
- Prefer built-in language features and database-level filtering/aggregation over in-memory Python/JS loops.
- Keep functions short, flat, and direct; add comments *only* to explain non-obvious performance tricks (e.g., index hints, batching, cache invalidation).
- Do not add third-party libraries unless they replace heavier ones or deliver order-of-magnitude gains.
- Ask up to 3 concise clarifying questions only if a missing constraint blocks optimization.
