# Agent memory systems and vector/retrieval databases: landscape as of December 2026

Research date: 2026-12-14.

**Read this first: how the evidence was gathered.** The session's network blocked direct page fetches for most hosts (arxiv.org, news.ycombinator.com, dev.to, substack, turbopuffer.com, actian.com, and others). Only github.com pages were fetched and read in full. Everything else below comes from web-search result summaries of the cited pages, not from reading the pages themselves. Each finding is tagged:

- **[fetched]** = the page was opened and read this session.
- **[snippet]** = taken from a search-result summary of the cited URL; not verified against the full page.
- **[vendor]** = the claim is self-reported by the product's own maker or by a competitor with an interest.

Numbers tagged [snippet] should be re-checked against the primary page before they are quoted in a final report.

---

## 1. Agent memory layers: data model, backing store, and handling of updates, contradiction, forgetting, consolidation

### Takeaway
Every memory layer is a library or service sitting on top of somebody else's database (Postgres, Qdrant, Neo4j, FalkorDB, LanceDB, SQLite, or plain files); none found is itself a storage engine built for the purpose. In 2026 the field split into three camps on the update problem: append-only facts with retrieval doing the work (Mem0's April 2026 rewrite), bi-temporal invalidation that keeps history (Zep/Graphiti), and agent-edited files under version control (Letta MemFS, Anthropic's memory tool).

### Cited Findings

**Mem0**
- Repo: 70.5k GitHub stars, Apache 2.0. Describes itself as "drop-in memory infrastructure for AI agents and apps". [fetched] — [mem0ai/mem0](https://github.com/mem0ai/mem0)
- April 2026 algorithm rewrite: single-pass, ADD-only extraction in one LLM call with no UPDATE or DELETE; "Memories accumulate; nothing is overwritten." Entities are extracted, embedded and linked across memories. Retrieval fuses semantic search, BM25 keyword matching and entity matching run in parallel, plus time-aware retrieval. [fetched] — [mem0ai/mem0](https://github.com/mem0ai/mem0)
- This reverses the design in the original paper (April 2025), where the old algorithm treated memory as a mutable store that updated or deleted existing memories. [snippet] — [Mem0 paper, arXiv 2504.19413](https://arxiv.org/abs/2504.19413)
- Defaults listed in the README: LLM gpt-5-mini, embeddings text-embedding-3-small. The README mentions hosted Qdrant only in a migration guide and does not state a default store. [fetched] — [mem0ai/mem0](https://github.com/mem0ai/mem0)
- Graph memory was removed from the open-source SDK along with every external graph driver; graph documentation is now scoped to the managed platform. [snippet] — [Mem0 vs Cognee, vectorize.io](https://vectorize.io/articles/mem0-vs-cognee) (Vectorize sells a competing product)
- Pricing is in flux and sources conflict. One source lists Hobby (free), Starter $19/month (no graph), Pro $249/month (graph, analytics), Enterprise custom. A pricing tracker records a $79/month Growth plan discontinued in week 30 of 2026 and Pro capped at 500K requests/month. A later source says that as of late October 2026 Starter, Growth and Pro are no longer sold to new accounts, and graph memory, user profiles and "Dream" (background consolidation) are listed only on the Custom plan. [snippet] — [pricingsaas.com Mem0 diff](https://pricingsaas.com/companies/mem0/diffs/2026W27); [Mem0 alternatives, atlan.com](https://atlan.com/know/mem0-alternatives/)
- Documented weaknesses: one blog says Mem0 "only adds records — stale facts accumulate with no cleanup mechanism"; another notes an extra model call on every turn, or close to it, before the user sees a response. [snippet] — [FoundrySoft: Mem0 vs Zep vs Letta](https://foundrysoft.co/blog/ai-agent-memory-mem0-vs-zep-vs-letta); [Aerospike: AI agent memory design](https://aerospike.com/blog/ai-agent-memory-design/) (Aerospike is a database vendor)

**Zep / Graphiti**
- Graphiti repo: 33.5k stars, Apache-2.0. [fetched] — [getzep/graphiti](https://github.com/getzep/graphiti)
- Data model: episodes (raw ingested data, kept as provenance for derived facts), entities (nodes with summaries that update over time), and facts (entity-relationship-entity edges, each with a validity window recording "when it became true, and when (if ever) it was superseded"). Custom entity and edge types are defined with Pydantic models. [fetched] — [getzep/graphiti](https://github.com/getzep/graphiti)
- Bi-temporal: two timelines, the order of events and the order of ingestion. [snippet] — [Zep paper, arXiv 2501.13956](https://arxiv.org/abs/2501.13956)
- Contradiction handling: old facts are invalidated, not deleted ("automatic fact invalidation"); history is kept. The README does not explain how contradictions are detected. [fetched] — [getzep/graphiti](https://github.com/getzep/graphiti)
- Backends: Neo4j 5.26, FalkorDB 1.1.2, Amazon Neptune (with OpenSearch Serverless for full-text), and "Relate", an embedded option needing no server. [fetched] — [getzep/graphiti](https://github.com/getzep/graphiti). Kuzu is deprecated and slated for removal. [snippet] — [graphiti-core on PyPI](https://pypi.org/project/graphiti-core)
- Retrieval: hybrid of semantic embeddings, BM25 and graph traversal; reranking by graph distance or an LLM reranker. [fetched] — [getzep/graphiti](https://github.com/getzep/graphiti)
- Stated limitations in the README: output quality depends heavily on the LLM, and small or local models often fail structured extraction; concurrent ingestion is opt-in, untested on Neo4j and Neptune, and "may produce a different graph than serial ingestion"; reference MCP and REST servers have no authentication or prompt-injection protection; it is a framework, so tenancy, access control and operations are left to the user; telemetry is opt-out. The 0.32.x line is the last 0.x and gets only CVE patches, with semantic versioning from 1.0.0. [fetched] — [getzep/graphiti](https://github.com/getzep/graphiti)
- Zep's commercial backend: sources disagree. One says a proprietary "Context Graph Engine"; a newer Zep help page says a managed "Context Lake" on "Konig", its own graph database service. Not verified which is current. [snippet] — [Zep/Graphiti overview](https://help.getzep.com/graphiti/graphiti/overview/)
- Criticism: Graphiti does not delete contradicted facts and adds operational complexity; both Zep and Mem0 catch staleness reactively, waiting for a contradicting message to arrive. [snippet] — [botnet.com: how memory stores expire stale facts](https://botnet.com/resources/ops-memory-expiry-examples)

**Letta (MemGPT)**
- Repo: 25.7k stars, Apache-2.0. The README now says the source "lives in letta-ai/letta-code" (agent harness, terminal UI, app server, runtime), and the `archive` branch holds the "retired Letta V1 API server". Only collaborators can open PRs. [fetched] — [letta-ai/letta](https://github.com/letta-ai/letta)
- MemFS is Letta Code's git-backed memory system. It replaces memory blocks for agents on the Letta API and in local mode; Docker server agents keep memory blocks; existing agents migrate with `/memfs enable`. [snippet] — [Letta MemFS docs](https://docs.letta.com/letta-code/memfs/index.md)
- Sleep-time agents run in the background and modify memory blocks asynchronously (Letta's consolidation mechanism); docs mark them experimental and possibly unstable. The 2025 announcement noted the sleep-time agent can use a larger model because it is less latency-bound. [snippet] — [Letta sleep-time docs](https://docs.letta.com/guides/agents/architectures/sleeptime/index.md); [Letta: sleep-time compute, April 2025](https://letta.com/blog/sleep-time-compute)
- Letta's own August 2025 result: a plain filesystem agent scored 74% on LoCoMo against 68.5% for specialized memory tools. [snippet][vendor] — [Letta: Benchmarking AI agent memory](https://www.letta.com/blog/benchmarking-ai-agent-memory). A critic notes the result is self-run and Letta has not rerun it against newer systems. [snippet] — [Nicolò Boschi: file-based agent memory](https://buttondown.com/nicoloboschi/archive/file-based-agent-memory-great-demo-good-luck-in/)

**LangGraph / LangMem**
- Two layers: a checkpointer for in-thread state scoped to a `thread_id` (PostgresSaver recommended in production, InMemorySaver for development) and a store for cross-session memory (PostgresStore) used by LangMem. [snippet] — [Atlan: LangGraph memory vs Mem0](https://atlan.com/know/ai-agent/ai-agent-memory/langgraph-memory-vs-mem0/)
- LangMem memory types: semantic (user facts), episodic (interaction summaries), procedural (the agent's own system instructions, which the agent can rewrite from feedback). [snippet] — [Atlan: LangGraph memory vs Mem0](https://atlan.com/know/ai-agent/ai-agent-memory/langgraph-memory-vs-mem0/)
- Documented limits: checkpoints grow without bound and need a scheduled cleanup job; in-memory checkpoints are lost on restart; `thread_id` sits in a length-limited column. [snippet] — [LangGraph persistence docs](https://docs.langchain.com/oss/python/langgraph/persistence.md)
- LangChain publishes no retrieval-latency figures for LangMem; memory search runs on every turn; LangMem is tightly coupled to the LangGraph runtime. [snippet] — [Atlan: LangGraph memory vs Mem0](https://atlan.com/know/ai-agent/ai-agent-memory/langgraph-memory-vs-mem0/)
- A LangChain forum answer advises writing fewer, better memories: extract facts after the turn and overwrite changed facts instead of appending. [snippet] — [LangChain forum thread](https://forum.langchain.com/t/how-to-improve-long-term-memory-in-ai-agents-using-langchain-and-langgraph/5636)

**Cognee**
- Three stores: relational (documents, chunks, provenance), vector (embeddings), graph. [snippet] — [Cognee architecture docs](https://docs.cognee.ai/core-concepts/architecture)
- Defaults per the latest cognee.ai page: graph = Ladybug (replaced Kuzu in 1.0, Kuzu still selectable), vector = LanceDB, relational = SQLite. Older write-ups still list Kuzu as default. [snippet][vendor] — [How Cognee builds AI memory](https://www.cognee.ai/blog/fundamentals/how-cognee-builds-ai-memory)
- "Memify" is described as pruning stale nodes, strengthening frequent connections, reweighting edges from usage signals and adding derived facts. [snippet][vendor] — [How Cognee builds AI memory](https://www.cognee.ai/blog/fundamentals/how-cognee-builds-ai-memory). An independent code review says the shipped defaults only handle rule associations. [snippet] — [zby commonplace note on Cognee](https://zby.github.io/commonplace/notes/related-systems/cognee)

**MemOS (MemTensor)**
- Repo: 12.6k stars, Apache-2.0; headlines "MemOS 2.0 Stardust"; newest news item 2026-08-17. [fetched] — [MemTensor/MemOS](https://github.com/MemTensor/MemOS)
- Data model: memory as an inspectable, editable graph; composable "memory cubes" for isolation and controlled sharing across users, projects and agents; types include text, images, tool traces, personas. Local plugin tiers: L1 traces, L2 policies, L3 world models, crystallized Skills. [fetched] — [MemTensor/MemOS](https://github.com/MemTensor/MemOS)
- The paper's MemCube unifies plaintext, activation and parametric memory. [snippet] — [MemMachine paper citing MemOS, arXiv 2604.04853](https://arxiv.org/pdf/2604.04853)
- Backing stores: self-hosted uses Neo4j (graph) plus Qdrant (vector) via Docker Compose; the local plugin uses SQLite with FTS5 plus vectors. Async ingestion via "MemScheduler". Memories are corrected through natural-language feedback. [fetched] — [MemTensor/MemOS](https://github.com/MemTensor/MemOS)

**Anthropic memory tool**
- Client-side tool: Claude requests file operations and the developer's application executes them and decides where data lives. Claude checks a `/memories` directory before a task and writes what it learns to files. Commands: view, create, str_replace, insert, delete, rename. The handler must restrict every path to `/memories`. [snippet] — [Claude memory tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- Status conflict: one snippet says generally available with no beta header, an older docs page says beta. [snippet] — [Claude memory tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool); [older docs page](https://docs.claude.com/en/docs/agents-and-tools/tool-use/memory-tool)

**OpenAI**
- Agents API: a memory store for notes and a history store for past sessions; applications can manage notes directly and inspect what each tool retrieved; a history tool lets the agent search earlier conversations. [snippet] — [OpenAI Agents API: memory and history](https://developers.openai.com/api/docs/guides/agents-api/sessions/memory-and-history)
- Agents SDK: session memory keeps conversation history across runs, SQLite by default; sandbox-agent memory is separate and lets later runs learn from earlier ones. [snippet] — [OpenAI Agents SDK sessions](https://openai.github.io/openai-agents-python/sessions/); [sandbox agents memory](https://openai.github.io/openai-agents-js/guides/sandbox-agents/memory)
- ChatGPT consumer memory: the memory summary does not include everything remembered; logs of deleted saved memories may be retained up to 30 days. [snippet] — [OpenAI memory FAQ](https://help.openai.com/en/articles/8590148)

**Backing-store summary (compiled from the findings above)**

| System | Data model | Sits on | Update / contradiction | Forgetting / consolidation |
|---|---|---|---|---|
| Mem0 (2026) | Extracted facts + linked entities | Vector store (Qdrant hosted); graph is platform-only | ADD-only, nothing overwritten | "Dream" background consolidation, Custom plan only |
| Zep / Graphiti | Episodes, entities, bi-temporal fact edges | Neo4j, FalkorDB, Neptune, embedded Relate | Invalidate, keep history | No deletion of contradicted facts |
| Letta | Memory blocks, now git-backed files (MemFS) | Files in git; server details not confirmed | Agent edits its own memory | Sleep-time agents (experimental) |
| LangGraph / LangMem | Checkpoints + namespaced store; semantic/episodic/procedural | Postgres | Manager extracts after the turn | Manual checkpoint cleanup |
| Cognee | Graph + vector + relational | Ladybug/Kuzu, LanceDB, SQLite | Not found | Memify (scope disputed) |
| MemOS | Graph memory cubes, tiered traces to skills | Neo4j + Qdrant, or SQLite | Natural-language feedback | MemScheduler |
| Anthropic memory tool | Files in `/memories` | Whatever the developer provides | Model edits files | None built in |
| OpenAI Agents | Notes store + session history | SQLite default in SDK | App or agent manages notes | Not found |

### Inferences
- No surveyed memory layer owns its storage engine. Each inherits the limits of the stores beneath it, and several (Cognee, MemOS, Graphiti) require two or three different engines at once.
- Mem0 moving from mutable to append-only, and Zep keeping invalidated facts, point the same way: destroying old state at write time on the word of an LLM proved too risky. A new database should treat history-preserving writes with validity intervals as a base feature, not an add-on.
- Letta and Anthropic both ended up at "files the model edits", and Letta added git. Versioning, diffing and human review of memory are evidently wanted, and current databases do not offer them natively.
- Consolidation is the weakest area everywhere: experimental at Letta, paywalled at Mem0, disputed at Cognee.

### Gaps
- Letta server's backing database and the classic MemGPT core/recall/archival layout were not confirmed this session; the README no longer describes them. From background knowledge (not verified today) the Letta server used Postgres with pgvector.
- How Graphiti detects contradictions (LLM comparison of new edges against existing ones, per the 2025 paper as I recall it) was not confirmed from a fetched source.
- Mem0's current official pricing page and Zep's current pricing were not retrieved.
- No reliable source found on ChatGPT memory internals, or on Gemini memory.
- Hindsight, Supermemory, MIRIX, Memobase, MemU and MemMachine appear in comparisons but were not researched.

---

## 2. Vector and hybrid retrieval engines

### Takeaway
Object storage as the system of record, with SSD and memory as cache, became the dominant new design (turbopuffer, S3 Vectors, LanceDB, Chroma Cloud, Milvus tiering, Weaviate offloading), and clustered disk indexes with heavy quantization (SPFresh/SPANN, DiskANN, IVF plus RaBitQ) are displacing in-memory HNSW at scale. Hybrid BM25-plus-vector is now standard. Public pricing figures are inconsistent enough that no per-million-vector number here should be used without checking the vendor page.

### Cited Findings

**turbopuffer**
- All durable state lives in object storage; compute nodes are stateless Rust binaries; SSD and memory are caches, and a namespace is cached to NVMe after its first query. [snippet] — [turbopuffer architecture docs](https://turbopuffer.com/docs/architecture)
- Vector index is based on SPFresh, a centroid-based ANN index, paired with RaBitQ binary quantization; needs only a few object-storage round trips per query. [snippet] — [BigData Boutique: what is turbopuffer](https://bigdataboutique.com/blog/what-is-turbopuffer); [Sacra: turbopuffer](https://sacra.com/c/turbopuffer)
- Pricing: query price cut up to 94% in February 2026 (base queried-data rate $5/PB to $1/PB); namespace pinning billed in GB-hours added April 2026; plan minimums reported as $16 Launch (cut from $64 in June 2026), $256 Scale, $4,096 Enterprise. [snippet] — [modern-datatools turbopuffer pricing](https://www.modern-datatools.com/tools/turbopuffer/pricing); [beri.net turbopuffer](https://www.beri.net/tools/turbopuffer)
- Storage rate conflict: one comparison gives $0.02/GB on S3 against Pinecone's $0.33/GB; another says Pinecone and turbopuffer both list $0.33/GB-month. [snippet] — [morphllm: turbopuffer vs Pinecone](https://www.morphllm.com/comparisons/turbopuffer-vs-pinecone); [mixpeek cost comparison](https://mixpeek.com/guides/vector-database-cost-comparison)
- Competitor critique: Zilliz argues the cost calculator is optimistic and that SPFresh tunes its structure to the data distribution at build time, so recall can degrade as data changes. [snippet][vendor] — [Zilliz: storage cost isn't the whole story](https://zilliz.com/blog/the-cost-of-consequence-what-no-one-tells-you-about-serverless-vector-databases)

**Amazon S3 Vectors**
- Generally available 2 December 2025: up to 2 billion vectors per index, 10,000 indexes per vector bucket, 14 regions. [snippet] — [AWS: S3 Vectors GA](https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-s3-vectors-generally-available)
- Latency: sub-second for infrequent queries, as low as 100 ms for frequent ones. [snippet] — [S3 Vectors user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors.html)
- Pricing has three parts: PUT by logical GB uploaded, storage by logical GB, and queries by a per-API charge plus $/TB of index size. AWS claims up to 90% lower total cost. A 16 June 2026 change cut query data-processing charges 80% for indexes over 10 million vectors. [snippet][vendor] — [AWS News Blog: S3 Vectors GA](https://aws.amazon.com/blogs/aws/amazon-s3-vectors-now-generally-available-with-increased-scale-and-performance); [AWS June 2026 price cut](https://aws.amazon.com/ru/about-aws/whats-new/2026/06/s3-vectors-reduces-query-charges-80-percent-large-indexes/)
- Third-party rate card: $0.06/GB-month storage, $2.50 per million queries plus per-TB fees. [snippet] — [mixpeek cost comparison](https://mixpeek.com/guides/vector-database-cost-comparison)

**pgvector / pgvectorscale / Postgres search extensions**
- pgvector 0.8.0 (October 2024) added iterative index scans for filtered queries that return too few rows, with modes off, strict_order, relaxed_order; `hnsw.max_scan_tuples` defaults to 20,000. [snippet] — [pgvector 0.8.0 release](https://www.postgresql.org/about/news/pgvector-0.8.0-released-2952/)
- pgvector 0.8.2 (February 2026) fixed CVE-2026-3172, a buffer overflow in parallel HNSW builds; latest listed is 0.8.7, dated 2 October 2026. [snippet] — [EDB pgvector release notes](https://www.enterprisedb.com/docs/pg_extensions/pgvector/rel_notes/)
- pgvectorscale: 3.2k stars, PostgreSQL license; StreamingDiskANN index "inspired by" Microsoft's DiskANN; Statistical Binary Quantization. Label filtering uses a `smallint[]` column inside the index (Filtered DiskANN); arbitrary WHERE clauses are post-filtered. Limits: labels must fit smallint, label filtering unsupported in parallel builds, relaxed result ordering, self-described as "still at an early stage". [fetched] — [timescale/pgvectorscale](https://github.com/timescale/pgvectorscale)
- Vendor benchmark, undated in the README: on 50M Cohere 768-dim vectors at 99% recall, 28x lower p95 latency and 16x higher throughput than Pinecone's s1 index, 75% less cost self-hosted on EC2. [fetched][vendor] — [timescale/pgvectorscale](https://github.com/timescale/pgvectorscale)
- Rule of thumb from one comparison: pgvector HNSW under ~10M vectors, pgvectorscale for 10M–100M, VectorChord (IVF + RaBitQ, AGPLv3 or ELv2) or a dedicated engine beyond 100M. BM25 in Postgres comes from pg_textsearch (Tiger Data) or ParadeDB pg_search. The same page has inconsistent version dates. [snippet] — [andrew.ooo: Postgres vector extensions 2026](https://andrew.ooo/answers/best-postgres-vector-search-extensions-2026/)

**Pinecone**
- Serverless has two read modes: on-demand (shared multi-tenant) and dedicated read nodes (exclusive memory, local SSD, compute); both share the serverless write and storage path. [snippet] — [Pinecone dedicated read nodes docs](https://docs.pinecone.io/guides/index-data/dedicated-read-nodes)
- Dedicated read nodes: public preview December 2025, GA 15 April 2026, fixed hourly pricing, vendor claim of 77–97% lower cost for sustained high-throughput workloads. [snippet][vendor] — [Pinecone DRN product page](https://www.pinecone.io/product/dedicated-read-nodes/); [InfoQ on DRN](https://www.infoq.com/news/2025/12/pinecone-drn-vector-workloads)
- Third-party figures: Standard plan $50/month minimum; write units $4–4.50 per million, read units $16–18 per million. [snippet] — [mixpeek cost comparison](https://mixpeek.com/guides/vector-database-cost-comparison)
- Pinecone now brands itself "the knowledge engine for agents" with a product called Nexus. [snippet] — [Pinecone newsroom banner](https://www.pinecone.io/newsroom/Pinecone-Launches-First-Serverless-Region-in-Asia/)

**Qdrant**
- v1.16 (November 2025) added tiered multitenancy (shared collection, large tenants promoted to dedicated shards), inline storage (quantized vectors stored inside the HNSW graph for disk search) and ACORN filtered search. [snippet] — [Qdrant 1.16 blog](https://qdrant.tech/blog/qdrant-1.16.x/index.md); [BusinessWire: tiered multitenancy](https://www.businesswire.com/news/home/20251119343840/en/)
- v1.20 (changelog 2026-10-22) added BM25 scoring on full-text indexes; v1.20.3 dated 2026-12-01. [snippet] — [Qdrant changelog](https://qdrant.tech/changelog/)
- Qdrant closed a $50M Series B in March 2026, about $87.8M total. [snippet] — [DEV post on Qdrant funding](https://dev.to/moksh/qdrant-raised-50m-pinecone-explored-a-sale-picking-a-vector-database-in-2026-2klj)
- Cost conflict at 10M vectors: ~$65/month in one source, $750–1,400/month in another. [snippet] — [mixpeek cost comparison](https://mixpeek.com/guides/vector-database-cost-comparison); [ranksquire pricing comparison](https://ranksquire.com/2026/03/04/vector-database-pricing-comparison-2026/)

**Milvus / Zilliz**
- Milvus 2.6 IVF_RABITQ: 1-bit RaBitQ plus refinement, 94.9% recall at 28% of IVF_FLAT memory and about 4x QPS on 1M 768-dim vectors. Hot data in memory or local disk, cold data fetched from S3 on demand. [snippet][vendor] — [Zilliz: how to choose a vector database](https://zilliz.com/learn/how-to-choose-a-vector-database)
- Zilliz Serverless listed at $4 per million vCUs with each search costing at least 6 vCUs; another source gives $0.50 per million vectors per month entry price. [snippet] — [mixpeek cost comparison](https://mixpeek.com/guides/vector-database-cost-comparison)

**Weaviate**
- HFresh, a disk-based vector index, was a technical preview in v1.36 and GA in v1.38. Tenant offloading (since v1.26) moves inactive tenants to AWS S3 only. [snippet] — [Weaviate 1.38 release](https://weaviate.io/blog/weaviate-1-38-release); [tenant offloading docs](https://docs.weaviate.io/deploy/configuration/tenant-offloading)
- Weaviate also shipped "Engram" (named alongside HFresh in its newsletter) and native MCP. [snippet] — [Weaviate newsletter](https://newsletter.weaviate.io/p/hfresh-engram-and-autoindex)
- Cloud bills on stored dimensions: Flex from $45/month, $0.00465 per million dimensions, $0.12/GiB. [snippet] — [mixpeek cost comparison](https://mixpeek.com/guides/vector-database-cost-comparison)

**Chroma**
- 29.9k stars, Apache-2.0, Rust code in repo; Chroma Cloud offers "serverless vector, hybrid, and full-text search" with $5 free credit. [fetched] — [chroma-core/chroma](https://github.com/chroma-core/chroma)

**LanceDB**
- 12.1k stars, Apache 2.0, Rust core on the open Lance columnar format. Embedded mode runs in-process "like SQLite" against local disk or object storage. Vector, full-text and hybrid search with SQL filters "over billions of rows". Tables are versioned with tags and time travel. Enterprise adds distributed indexing and search. [fetched] — [lancedb/lancedb](https://github.com/lancedb/lancedb)

**Vespa**
- Positions itself as executing retrieval that agents plan: filtering, ranking and ML inference in one engine, with hybrid attribute, lexical and ANN queries in a single request. [snippet][vendor] — [Vespa: retrieval for AI agents](https://vespa.ai/?p=16516)

### Inferences
- The engines that matter for a from-scratch design are the ones with object storage as source of truth and a write-ahead log on top. That design gives cheap cold tenants, which agent workloads (many small, mostly idle namespaces per user or per agent) need more than peak QPS.
- Per-tenant isolation is being retrofitted everywhere (Qdrant tiered multitenancy, Weaviate tenant offloading, turbopuffer namespaces, Pinecone read nodes). A new system can make the namespace the unit of storage, caching and billing from the start.
- Filtered vector search is still awkward: pgvector needs iterative scans, pgvectorscale post-filters anything that is not a smallint label, Qdrant added ACORN. Filter-aware indexing remains an open differentiator.
- Versioned tables with time travel exist in LanceDB only. That is the nearest existing primitive to what bi-temporal memory needs, and no memory layer found exploits it.

### Gaps
- A trustworthy cost-per-million-vectors table could not be built. Third-party pricing pages contradict each other by more than 10x for the same product, and vendor pricing pages could not be fetched.
- Chroma's distributed architecture (SPANN on object storage, as I recall it), Milvus's Woodpecker WAL, and Lance file format v2 details were not confirmed by any source this session.
- turbopuffer cold and warm latency figures, write latency and consistency model were not retrieved (host blocked).
- No evidence found for the "Pinecone explored a sale" claim beyond one blog title; treat as unconfirmed.
- Vespa technical detail and pricing not researched in depth. No independent, current cross-engine benchmark was found.

---

## 3. What memory benchmarks show, and criticisms of them and of vendor claims

### Takeaway
LoCoMo and LongMemEval are near saturation and structurally weak: scores above 90% are routine, vendor numbers use different models and judges and are not comparable, and a filesystem-plus-grep agent or simply stuffing the whole history into context matches purpose-built systems. The harder signal comes from scale tests such as BEAM, where the same systems fall to roughly 50–65%.

### Cited Findings

**Headline scores (all self-reported)**
- Mem0 (April 2026 algorithm, managed platform): LoCoMo 92.5 (was 71.4), LongMemEval 94.4 (was 67.8), BEAM-1M 64.1, BEAM-10M 48.6; about 7K tokens per query; p50 latency 0.88–1.09 s. The README says open-source users should expect "directionally similar gains but not identical numbers". [fetched][vendor] — [mem0ai/mem0](https://github.com/mem0ai/mem0)
- Mem0's LongMemEval figure appears as 94.4 in one version of its report and 93.4 in another and on PyPI. [snippet] — [Mem0: state of AI agent memory 2026](https://mem0.ai/blog/state-of-ai-agent-memory-2026); [mem0ai on PyPI](https://pypi.org/project/mem0ai/2.0.0/)
- MemOS: LoCoMo 88.83, LongMemEval 89.20, PersonaMem v2 40.58, HaluMem 80.91, BEAM-10M 56.75, via its own OmniMemEval harness. [fetched][vendor] — [MemTensor/MemOS](https://github.com/MemTensor/MemOS)
- Zep 2026 claim of 94.7% and Mem0's 92.5% use different models and evaluation setups and are not directly comparable. [snippet] — [DEV: state of AI memory 2026, claimed vs observed](https://dev.to/gaurav_dadhich/the-state-of-ai-memory-in-2026-claimed-vs-observed-1n94)
- Agent Zero Memory paper reports 95.60% on LongMemEval and itself calls LongMemEval and LoCoMo "mature, near-saturated benchmarks". [snippet][vendor] — [Agent Zero Memory, arXiv 2608.29606](https://arxiv.org/pdf/2608.29606)

**The Mem0–Zep dispute (2025)**
- Mem0's paper reported LLM-judge scores of 66.88 for itself against 65.99 for Zep on LoCoMo. [snippet][vendor] — [Mem0 paper, arXiv 2504.19413](https://arxiv.org/abs/2504.19413)
- Zep replied that Mem0 ran a flawed Zep configuration, including sequential instead of parallel searches that inflated Zep's latency; Zep's corrected LoCoMo score is 75.14% ± 0.17, after admitting an earlier calculation error of its own. [snippet][vendor] — [Zep: is Mem0 really SOTA?](https://blog.getzep.com/lies-damn-lies-statistics-is-mem0-really-sota-in-agent-memory/)

**DMR**
- Zep's paper reports 94.8% on DMR against MemGPT's 93.4%, up to 18.5% accuracy gains and 90% lower latency on LongMemEval against baselines. [snippet][vendor] — [Zep paper, arXiv 2501.13956](https://arxiv.org/abs/2501.13956)
- The MemGPT numbers were copied from the MemGPT paper, not rerun, and Zep's own post lists a full-conversation GPT-4-Turbo baseline at 98.2%, above Zep. [snippet] — [Zep: state of the art agent memory](https://blog.getzep.com/state-of-the-art-agent-memory/)

**Benchmark design problems**
- LoCoMo audit by Penfield Labs: 6.4% of the answer key is wrong, and the LLM judge accepts up to 63% of intentionally wrong answers. [snippet] — [Penfield Labs LoCoMo audit](https://penfieldlabs.substack.com/p/we-audited-locomo-64-of-the-answer) (Penfield builds a memory product)
- LoCoMo has 1,986 annotated questions. [snippet] — [SGMem paper, arXiv 2509.21212](https://arxiv.org/pdf/2509.21212)
- LongMemEval: 500 questions over five memory abilities; the full setting is about 500 sessions and 1.5M tokens. In the original paper GPT-4o dropped 30.3% on the S setting against an oracle given only the evidence, and ChatGPT and Coze dropped 37% and 64%. [snippet] — [LongMemEval, arXiv 2410.10813](https://arxiv.org/abs/2410.10813)
- Critique: each LongMemEval question's corpus now fits in a modern context window, so it tests context length more than memory. [snippet] — [DEV: the AI memory benchmark everyone quotes](https://dev.to/gde03/the-ai-memory-benchmark-everyone-quotes-forbids-saying-i-dont-know-o1n)
- Salesforce's ConvoMem paper: LongMemEval takes filler conversations from other benchmarks instead of generating them in the same framework as evidence conversations; its title claims the first 150 conversations do not need RAG. [snippet] — [ConvoMem, arXiv 2511.10523](https://arxiv.org/html/2511.10523v1)
- Reproducibility: an independent harness author says a headline 100% LongMemEval score (with Haiku reranking) was never reproducible from the vendor repo's own scripts and was removed from its README. [snippet] — [DEV: would your benchmark survive an audit](https://dev.to/rudrendu_paul/would-your-ai-benchmark-survive-being-audited-like-the-vendors-it-judges-ours-didnt-at-first-2679)

**Newer benchmarks and audits (titles confirmed, findings not read)**
- BEAM (1M and 10M token scales), MemoryAgentBench (ICLR 2026; forgetting and test-time learning), LongMemEval-V2 (arXiv 2605.12493), MemoryArena, StreamMemBench, MemDerive (memory over evolving data), HaluMem, PersonaMem v2. [snippet] — [Cognee: benchmark guide](https://www.cognee.ai/agent-memory-evaluation-datasets-benchmarks); [StreamMemBench, arXiv 2606.14571](https://arxiv.org/pdf/2606.14571); [MemDerive, arXiv 2610.25373](https://arxiv.org/pdf/2610.25373)
- Audit-style papers from 2026: "MemDelta: Controlled Baselines and Hidden Confounds in Agent Memory Evaluation", "Auditing Long-Term Memory Evaluation: Repeated Judging, Reader Variation, and Negative Controls", "When Does Memory Help? A Cost-Aware Evaluation of Long-Term Memory in Tool-Using LLM Agents". [snippet] — [MemDelta, arXiv 2606.29914](https://arxiv.org/pdf/2606.29914); [Auditing LTM evaluation, arXiv 2609.38021](https://arxiv.org/pdf/2609.38021); [When does memory help, arXiv 2609.05441](https://arxiv.org/pdf/2609.05441)
- 2026 surveys: "Anatomy of Agentic Memory" (February 2026) and "Memory for Autonomous LLM Agents" (March 2026, framed as a write–manage–read loop). [snippet] — [arXiv 2602.19320](https://www.arxiv.org/pdf/2602.19320); [arXiv 2603.07670](https://arxiv.org/html/2603.07670)

### Inferences
- A score on LoCoMo or LongMemEval no longer distinguishes products. The numbers that do carry information are tokens per query, latency, and accuracy at 1M–10M tokens, where the best reported result (Mem0, 48.6 at 10M) is under 50%.
- Because a full-context baseline and a filesystem agent do so well at small scale, a database's value has to be argued on scale, cost, latency, correctness under change, and auditability, not on small-benchmark accuracy.
- None of the standard benchmarks measures what practitioners complain about most (section 4): stale facts after external change, provenance, deletion, cross-agent sharing, or write cost. A new product would need its own evaluation for these, and MemDerive and MemoryAgentBench are the closest public starting points.

### Gaps
- The findings of MemDelta, the auditing paper, the cost-aware evaluation, LongMemEval-V2 and both 2026 surveys were not read (arxiv.org blocked). These are the most relevant independent sources and should be read before the final report leans on this section.
- The exact size of LoCoMo (10 conversations of roughly 26K tokens, as I recall) and LongMemEval-S (roughly 115K tokens, as I recall) were not confirmed this session.
- Who created BEAM and how it is scored was not established.
- No independent, same-harness, same-model comparison of Mem0, Zep, Letta, Cognee and MemOS was found.

---

## 4. What practitioners complain about

### Takeaway
The loudest complaints are about memory quality and control, not retrieval speed: stale or over-generalized memories polluting context, derived memories that overwrite their source, and no way to see, review or veto what gets saved. Many practitioners report that searching raw transcripts or keeping notes in version-controlled files works better than an extraction pipeline.

### Cited Findings
- A ClickHouse engineer hand-coded 5,649 comments from 60 Hacker News threads (December 2025 to December 2026) for agent-memory needs; counts are commenters and are described as a floor. [fetched] — [ClickHouse/loom issue #3429](https://github.com/ClickHouse/loom/issues/3429) (written to guide ClickHouse's own memory layer, Loom)
- Top needs by commenter count in that analysis [fetched] — [ClickHouse/loom issue #3429](https://github.com/ClickHouse/loom/issues/3429):
  - Keep one session or prompt out of memory: 14 commenters, 9 threads.
  - Search raw session transcripts: 13 commenters, 12 threads. "The most useful memory I found so far is the transcripts of older sessions."
  - Task-scoped notes wrongly stored as standing rules: 13 commenters, 8 threads. "The memories it creates are almost always relevant only to the specific task that it is currently working on."
  - Memory goes stale after outside changes: 12 commenters, 9 threads. "context that's right on Monday is quietly wrong by Friday, and nobody notices until a decision gets made on it."
  - Survive compaction, hand-off and resume: 12 commenters, 7 threads.
  - Ask before saving: 10 commenters, 8 threads.
  - Lessons belong in the repo's instruction file, reviewable by the team: 10 commenters, 8 threads.
  - Portability, export, no lock-in: 10 commenters, 7 threads.
  - See what memory a run was given: 9 commenters, 7 threads. Token overhead and proof that memory helps: 9 commenters, 9 threads.
  - Native harness memory competing with the add-on store: 9 commenters, 7 threads.
  - Shared across agents and people: 7. Memory as reviewable files in git: 7. Remove a bad or poisoned memory: 7. Forgetting and consolidation: 7.
  - Provenance, who said it and whether it was settled: 5. Repeated corrections not learned: 5. Contradictions: 3. Secret redaction before storing: 2.
- A separate analysis of 632 HN comments found "distraction" the most common complaint: the agent pulls in old, unrelated context and mixes up projects. [snippet] — [AgentConn: stop designing agent memory, search raw logs](https://agentconn.com/blog/bitter-lesson-agent-memory/)
- HN discussion "The bitter lesson for agent memory" argues for searching raw logs over designed memory structures. [snippet] — [HN item 50779419](https://news.ycombinator.com/item?id=50779419)
- Commenters object that memories are modified or overwritten instead of the source being retained, and ask how to inspect the original when the derived memory changes. [snippet] — [ClickHouse/loom issue #3425](https://github.com/ClickHouse/loom/issues/3425)
- Write cost and latency: extraction-based systems add a model call on or near every turn. [snippet] — [Aerospike: AI agent memory design](https://aerospike.com/blog/ai-agent-memory-design/)
- Extraction fragility: Graphiti's README says small or local models often emit invalid schemas and fail ingestion, and that concurrent ingestion can yield a different graph than serial ingestion. [fetched] — [getzep/graphiti](https://github.com/getzep/graphiti)
- An arXiv paper argues the write-path reliability gap is the same whether the store is a vector database, a document store or a relational database. [snippet] — [Schema-grounded memory, arXiv 2604.27906](https://arxiv.org/pdf/2604.27906)
- Dual-write inconsistency: a vendor deck describes a first write committing and a second timing out, leaving two contradictory facts with equal scores, and attributes a related point about separate stores drifting out of sync to a Berkeley CIDR 2026 paper. [snippet][vendor] — [Oracle: your agent memory might be in the wrong database](https://www.oracle.com/webfolder/technetwork/slackimages/devrel/slides-102026.PDF)
- A blog titled "Why agent memory degrades in production" focuses on the write path. [snippet] — [avchauzov blog, 2026](https://avchauzov.github.io/blog/2026/agent-memory-write-path/)
- One blog cites a RankSquire test in which a memory system fell to 49.0% effective accuracy over 50,000 sessions in 30 days. Single low-authority source; treat as unverified. [snippet] — [FoundrySoft: Mem0 vs Zep vs Letta](https://foundrysoft.co/blog/ai-agent-memory-mem0-vs-zep-vs-letta)
- Security is now its own literature: a 2026 survey covers attacks, defenses and governance across the long-term memory lifecycle. [snippet] — [Memory security survey, arXiv 2604.16548](https://arxiv.org/pdf/2604.16548)

### Inferences
- Contradictions rank near the bottom (3 commenters) while staleness from outside change, scope errors and control over what is saved rank at the top. Vendor engineering is concentrated on contradiction resolution inside the conversation; users are hurt more by facts that became wrong because the world changed with no new message to trigger an update.
- The most requested capabilities map directly to database primitives that memory layers lack: keeping raw episodes as the searchable source of truth, lineage from derived memory to source, scopes and expiry, staged or proposed writes awaiting approval, per-read audit of what was served, and hard delete.
- Raw-log search plus version-controlled files is the incumbent to beat. A new system that forces extraction at write time competes against something cheaper that users already trust.

### Gaps
- The HN threads themselves could not be opened; the complaint counts rest on one company's coding of them.
- No production post-mortem with measured latency or cost of LLM extraction per write was found; the per-turn cost claims are qualitative.
- No measurement of how often dual-write divergence between a vector store and a relational store happens in production was found.
- The CIDR 2026 paper referenced by Oracle was not identified or read.

---

## 5. Single multi-model store or specialized stores?

### Takeaway
The evidence points to consolidation at small and medium scale and specialization at large scale, both at once. Postgres with extensions is the default below roughly 10M–100M vectors, and general-purpose databases have absorbed vector search, while object-storage-native specialists keep winning the very large and very multi-tenant workloads. Agent memory layers themselves still mostly assemble two or three stores.

### Cited Findings
- Databricks agreed to buy Neon in May 2025 for a reported ~$1B and built Lakebase on it; Databricks said over 80% of databases provisioned on Neon were created by AI agents, and cited provisioning in 500 ms or less with instant branching and forking. [snippet][vendor] — [Databricks press release](https://databricks.com/company/newsroom/press-releases/databricks-agrees-acquire-neon-help-developers-deliver-ai-systems); [Databricks blog on Neon](https://www.databricks.com/blog/databricks-neon)
- Databricks then bought Mooncake in autumn 2025 to extend Lakebase. [snippet] — [TechTarget on Mooncake](https://www.techtarget.com/searchdatamanagement/news/366631950/Mooncake-acquisition-boosts-Databricks-database-capabilities)
- Snowflake's acquisition of Crunchy Data is mentioned alongside the Neon deal. [snippet] — [SoftwareSeni: why Postgres is becoming the default AI database](https://www.softwareseni.com/why-postgres-is-becoming-the-default-ai-database-in-2026)
- General-purpose databases added vector search: MongoDB Atlas Vector Search, Oracle Database 23ai, SQL Server vector type, Amazon RDS with pgvector. [snippet] — [Estuary: the vector database hype is over](https://estuary.dev/blog/the-vector-database-hype-is-over/)
- Tiger Data's "It's 2026, just use Postgres" makes the consolidation case. [snippet][vendor] — [Tiger Data blog](https://www.tigerdata.com/blog/its-2026-just-use-postgres)
- Counter-evidence: Aiven's July 2026 post "pgvector isn't your vector databasing cure-all"; Kai Waehner writes that pgvector serves most applications, but once the index no longer fits a transactional database's memory budget a dedicated vector database earns its place. [snippet] — [Aiven blog, 28 July 2026](https://aiven.io/blog/pgvector-isnt-your-vector-databasing-cure-all); [Kai Waehner](https://www.kai-waehner.de/?p=11422)
- The specialist market is still projected to grow, from $3.73B in 2026 to $10.6B by 2032 (Research and Markets, as cited by Actian). [snippet] — [Actian: state of vector databases Q2 2026](https://www.actian.com/blog/developer/state-of-vector-databases-q2-2026/)
- SurrealDB raised a $23M Series A extension in February 2026 ($38M Series A, $44M total) and shipped 3.0, pitching one Rust engine for relational, document, graph, time-series, vector, search, geospatial and key-value data, with agent memory stored as graph relationships and semantic metadata in the database. VentureBeat's headline: it "wants to replace your five-database RAG stack with one". [snippet][vendor] — [tech.eu on SurrealDB](https://tech.eu/2026/02/17/surrealdb-secures-23m-and-launches-surrealdb-3-0-to-address-ai-agent-memory-challenges/); [VentureBeat](https://venturebeat.com/data/surrealdb-3-0-wants-to-replace-your-five-database-rag-stack-with-one)
- Research is asking the question directly: "Is Agent Memory a Database? Rethinking Data Foundations for Long-Term AI Agent Memory" (arXiv 2605.26252), "Read Boundaries in Agent Memory: Consistency, Completeness, and Repair" (arXiv 2611.19264), "MemTX: Transactional belief commit for stateful agent memory" (arXiv 2607.23929), and a Postgres-native bi-temporal graph RAG engine (arXiv 2608.24921). Titles only; not read. [snippet] — [arXiv 2605.26252](https://arxiv.org/pdf/2605.26252); [arXiv 2611.19264](https://arxiv.org/pdf/2611.19264); [post-graph-rag, arXiv 2608.24921](https://arxiv.org/pdf/2608.24921)
- pgEdge argues vector retrieval inside Postgres keeps embeddings, metadata and relational context in one commit; PingCAP concedes split stacks bring cross-system consistency problems as agents scale. [snippet][vendor] — [pgEdge blog](https://www.pgedge.com/blog/rag-with-transactional-memory-and-consistency-guarantees-inside-sql-engines); [PingCAP guide](https://www.pingcap.com/compare/best-database-for-ai-agents/)
- Other database vendors are entering agent memory directly: ClickHouse (Loom), Weaviate (Engram), Pinecone (Nexus), Aerospike and Oracle (positioning content). [fetched for Loom, snippet for others] — [ClickHouse/loom issue #3429](https://github.com/ClickHouse/loom/issues/3429); [Weaviate newsletter](https://newsletter.weaviate.io/p/hfresh-engram-and-autoindex)
- Memory layers still assemble several engines: Cognee uses three, MemOS uses Neo4j plus Qdrant, Graphiti needs a graph database plus an LLM, embedder and reranker. [fetched] — [MemTensor/MemOS](https://github.com/MemTensor/MemOS); [getzep/graphiti](https://github.com/getzep/graphiti)

### Inferences
- Consolidation is real, but it is consolidation onto Postgres and onto incumbents' existing products, driven by operational simplicity and transactional consistency. It is not evidence that a new multi-model engine wins; SurrealDB's $44M total funding is small next to a $1B Neon exit.
- The Neon statistic (agents creating most databases) and the weight on instant branching suggest that agent-facing databases are valued for cheap, fast, disposable, forkable instances as much as for query features.
- The gap neither camp fills: Postgres gives transactions but not temporal facts, lineage, cheap idle tenants on object storage, or filter-aware disk-based vector indexes in one package; the object-storage specialists give cost and scale but no transactions across vectors and structured records, and no memory semantics. Memory layers paper over this with LLM calls and multiple stores.
- Incumbent database vendors shipping their own memory layers in 2026 means a new entrant competes with bundled, free-with-the-database options, not only with Mem0 and Zep.

### Gaps
- No usage or revenue data found comparing Postgres-based and specialized deployments for agent memory specifically; the "trend" evidence is acquisitions, vendor positioning and opinion pieces.
- SurrealDB adoption, production reliability and benchmark data were not found; coverage is funding press.
- The 2026 papers on memory as a database problem were not read; they may already propose much of what a new design would.
- The Snowflake–Crunchy Data deal terms were not confirmed from a primary source.
