# Engine build techniques and lessons for a from-scratch (agent-oriented) database, as of December 2026

Research-method note for the report writer: in this session WebFetch was blocked for most primary hosts (cs.cmu.edu, jepsen.io, turso.tech, turbopuffer.com, dolthub.com, lancedb.com, theregister.com, lesswrong.com, yage.ai). Only github.com was fetchable. Almost everything below therefore comes from search-result extracts of the cited pages, not from full reads. Where a claim rests on a secondary source, a single source, or a vendor's own numbers, it is marked. Facts I know only from training memory and could not re-source this session are placed under Inferences or Gaps, never under Cited Findings.

## 1. Storage engines: LSM vs B-tree vs CoW B-tree vs Bf-tree; columnar formats; how snapshots, forks and time travel are implemented (Neon, Aurora, Dolt, LanceDB)

### Takeaway
Cheap branching comes from one of three mechanisms: (a) a log plus immutable layer files addressed by (key, LSN) (Neon), (b) content-addressed Merkle B-trees with structural sharing (Dolt prolly trees), or (c) immutable data files plus versioned manifests (Lance, SlateDB clones). All three make a fork an O(1) metadata operation; the cost shows up later as read-path reconstruction, compaction/GC complexity, and (for prolly trees) a historical write/read tax that Dolt needed about five years to engineer away.

### Cited Findings

**Neon / Lakebase (log + layer files, GetPage@LSN)**
- Neon's storage combines a Paxos-based WAL quorum across safekeepers (defines commit), a pageserver that reconstructs page versions on demand, and object storage for immutable long-term history. Safekeepers hold WAL until the pageserver has processed and uploaded it. — [Neon: WAL + S3, Lakebase storage for the era of agents](https://neon.com/blog/wal-s3-lakebase-storage-for-the-era-of-agents)
- Layer files: image layers are full snapshots of a key range at one LSN; delta layers hold WAL changes for a key range across an LSN span. A GetPage@LSN request searches downward from the requested key/LSN, collecting deltas until it hits an image, then replays the WAL records on top. Background compaction and GC keep layers bounded; layers outside the retention window are garbage collected. — [Neon: get-page-at-lsn](https://neon.com/blog/get-page-at-lsn)
- Reported read-path cost: p90 stayed under 1 delta per GetPage, i.e. most requests are served straight from an image with no replay (vendor-reported). — [Databricks: Built on object storage, served from cache](https://www.databricks.com/blog/built-object-storage-served-cache)
- A branch is created logically at an LSN; the pageserver reconstructs state as of that moment, with no data copy. The same mechanism provides point-in-time restore. — [Neon: PITR deep dive](https://neon.com/blog/pitr-deep-dive)
- Branches are copy-on-write views over shared storage; a branch shares its parent's data and stores only what diverges. — [Databricks: database branching](https://www.databricks.com/en/blog/database-branching-postgres-git-style-workflows-databricks-lakebase)
- Agent demand signal: Databricks says the share of Neon databases created by agents grew from 30% to 80%, with agents out-creating humans 4 to 1 (vendor claim). — [Databricks + Neon](https://www.databricks.com/blog/databricks-neon)
- A PVLDB vol. 19 paper with Pandis as an author exists at this URL; I could not read it, so its contents are unverified. — [PVLDB vol19 p4385](https://www.vldb.org/pvldb/vol19/p4385-pandis.pdf)

**Dolt (prolly trees)**
- Historical cost of the versioned storage engine: in 2021 Dolt was about 7x MySQL on sysbench writes and 9x on reads. — [DoltHub: Dolt vs MySQL, how it started](https://dolthub.com/blog/2021-02-03-dolt-vs-mysql)
- A 2022 storage-format rewrite made Dolt roughly 3x faster than the old engine. — [DoltHub: new format default](https://www.dolthub.com/blog/2022-09-30-new-format-default/)
- End of 2024: "10% slower than MySQL". — [DoltHub 2024 perf summary](https://dolthub.com/blog/2024-12-23-2024-perf-summary)
- December 2025: sysbench parity with MySQL; January 2026: parity on read benchmarks. — [DoltHub: Dolt is as fast as MySQL](https://dolthub.com/blog/2025-12-04-dolt-is-as-fast-as-mysql/); [DoltHub: more read performance wins](https://dolthub.com/blog/2026-01-06-more-read-performance-wins)
- June 2026: DoltHub built DoltLite (SQLite with its B-tree replaced by a prolly tree, keeping SQLite's SQL engine) to isolate the "prolly tree tax" from SQL-engine differences. The numeric results were not visible in the search extract. — [DoltHub: How fast is DoltLite](https://dolthub.com/blog/2026-06-08-how-fast-is-doltlite/)
- DoltLite was reportedly built with a multi-agent coding orchestrator (Gas Town); secondary source. — [daily.dev: A week in Gas Town](https://daily.dev/posts/a-week-in-gas-town-gptja6d9g.md)

**Lance (immutable files + versioned manifests)**
- A Lance table is a versioned collection of fragments, data files, deletion files and indices; each version points to an immutable manifest (`_versions/*.manifest`). A newer naming scheme reverses and zero-pads the version number so the latest version is found quickly by object-store listing. — [Lance format docs](https://lance.readthedocs.io/en/latest/format.html)
- Branches are stored as JSON files in a branches directory; tags are always stored at the root dataset under `_refs/tags/`. Source is a personal mirror of the spec, so verify against the official repo. — [Lance branch/tag spec (mirror)](https://jackye1995.github.io/lance/format/table/branch_tag/)
- A LanceDB engineering post dated 16 Feb 2026 describes unifying branching, tagging and shallow clone on a "multi-base" architecture, where a shallow clone references data files outside its own directory (zero-copy). Seen only via the blog index. — [LanceDB engineering blog](https://www.lancedb.com/blog/category/engineering)
- Lance file format 2.1 was declared stable on 3 Oct 2025; crate version constants list 2.0 through 2.3, so 2.1 is not the newest. — [LanceDB: Lance file 2.1 stable](https://www.lancedb.com/blog/lance-file-2-1-stable)

**Bf-tree**
- Bf-Tree (Microsoft Research with Xiangpeng Hao, VLDB 2024) separates cache pages from disk pages and uses a variable-length buffer pool of "mini-pages" that cache hot records and absorb writes. Authors' results on a YCSB-like workload (100M 32-byte records): 2.5x faster than RocksDB for scans, 6x faster than a B-tree for writes, 2x faster than both for point lookups. No independent reproduction found. — [Bf-Tree paper, PVLDB 17](https://vldb.org/pvldb/vol17/p3442-hao.pdf)
- It is published as an open-source Rust crate; the README lists SSD GC burden from in-place writes as a future concern. — [bf-tree crate README](https://docs.rs/crate/bf-tree/0.5.0/source/doc/README.md)

**Copy-on-write B-trees (LMDB, redb) and Rust LSMs (fjall)**
- redb stores data in copy-on-write B+trees, is "loosely inspired by lmdb", and offers MVCC for concurrent readers and a writer without blocking, plus savepoints and rollbacks. — [redb README](https://docs.rs/crate/redb/3.1.2/source/README.md)
- redb's self-published benchmarks: LMDB wins bulk load (9232 ms vs 17063 ms) and batch writes (942 ms vs 1595 ms); redb wins individual writes (920 ms vs LMDB 1598 ms, fjall 3488 ms). The redb 5.0.0 README shows fjall ahead on small batch writes (254K vs 79.2K keys/s). — [redb 3.1.2 README](https://docs.rs/crate/redb/3.1.2/source/README.md); [redb 5.0.0](https://docs.rs/crate/redb/5.0.0)
- Independent 700M-key test: LMDB 3.2 µs vs redb 4.8 µs lookups, both with write latency rising as the tree deepens; redb peak RSS 1,180 MB vs LMDB 63,740 MB; disk 62.9 GB vs 71.3 GB. — [The Quest for Microsecond Lookups on 1 billion Solana Keys](https://bangnbx.github.io/posts/the-quest-for-microsecond-lookups-on-1-billion-solana-keys.html)

**Columnar formats**
- Vortex was accepted as an LF AI & Data project on 6 Aug 2025 (incubation stage). Project claims versus Parquet: 100x faster random access, 10-20x faster scans, 5x faster writes at similar compression. Not independently verified. — [Linux Foundation press release](https://www.linuxfoundation.org/press/lf-ai-data-foundation-hosts-vortex-project-to-power-high-performance-data-access-for-ai-and-analytics)
- Pavlo's 2025 review reportedly notes that 94% of Parquet files analysed in the wild use only v1 features from 2013, and (per a secondary summary) that five new columnar formats launched in 2025. — [HN thread on Databases in 2025](https://news.ycombinator.com/item?id=46496103); [Pavlo: Databases in 2025](https://www.cs.cmu.edu/~pavlo/blog/2026/01/2025-databases-retrospective.html)

### Inferences
- For an agent database where forks are the dominant operation (see the Neon 80% figure), the fork primitive should be a metadata write, and the engineering budget should go to GC, compaction and bounded read reconstruction, because that is where all three surveyed designs pay.
- Manifest-versioned immutable files (Lance/SlateDB style) are the cheapest of the three to build for a small team: no page server, no content-addressed chunker, and object stores give atomic manifest swap via conditional writes (section 2). The trade is weaker OLTP point-write behaviour.
- Prolly trees uniquely give cheap diff and three-way merge (Merkle DAG), which matters if agents must merge branches rather than just discard them. Dolt's 2021 to 2025 trajectory (9x slower to parity) is a realistic measure of the tuning effort.
- Bf-tree's numbers are attractive but single-source; treat it as a candidate hot-tier index, not a foundation.

### Gaps
- Aurora's storage design (log-is-the-database, 6-way quorum, clone via copy-on-write pages) was not researched this session; no sourced findings.
- Nimble (Meta) and F3: no sourced findings beyond F3 being listed as research in the Vortex README.
- Dolt merge/diff cost numbers and the DoltLite prolly-tree-tax figures were not retrievable (dolthub.com blocked).
- No measured numbers for Neon branch creation time, cold-start latency or storage cost per branch.
- No write-amplification measurements comparing LSM, CoW B-tree and Bf-tree from a neutral source.

## 2. Object-storage-native ("diskless") designs: SlateDB, turbopuffer, WarpStream, Neon, TigerBeetle, S3 conditional writes, NVMe tiering

### Takeaway
The standard 2026 recipe is: object storage as the only durable store, batched group-commit writes (hundreds of ms on S3 Standard), conditional PUTs for manifest CAS and writer fencing, and an NVMe plus memory cache so warm reads never touch S3. Cold reads cost roughly 0.4 to 1 s; warm reads are tens of ms or less.

### Cited Findings
- S3 conditional writes: on 25 Nov 2024 AWS added If-Match (ETag compare) so applications can "offload compare and swap operations to S3", at no extra charge in all regions. If-None-Match makes a PUT create-only; concurrent losers get 412 Precondition Failed. — [AWS What's New, Nov 2024](https://aws.amazon.com/about-aws/whats-new/2024/11/amazon-s3-functionality-conditional-writes); [S3 user guide: conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- Conditional requests are also documented for Cloudflare R2, OVH, CoreWeave and (2026) Apache Ozone, so the primitive is portable. — [Cloudflare R2 conditional operations](https://developers.cloudflare.com/r2/api/s3/conditional-operations/); [Apache Ozone blog, Jul 2026](https://ozone.apache.org/blog/2026/07/08/ozone-s3-conditional-request)
- SlateDB uses conditional object creation as its fencing point: the writer creates the next manifest or WAL object with `If-None-Match: *`. — [Apache Ozone blog](https://ozone.apache.org/blog/2026/07/08/ozone-s3-conditional-request)
- SlateDB: embedded LSM in Rust, Apache 2.0, Commonhaus Foundation member. Writes go to an in-memory WAL and memtable and flush periodically as SSTs to object storage; `put` returns a handle and callers choose `await_durable` or lower latency. Features: transactions, merge operator, clones, range deletes, CDC, block cache, local SST disk cache, bloom filters; checkpoints via RFC. Releases about every two months, reads the three previous minor storage formats, no API stability guarantee. Bindings: Go, Java, Node, Python. Listed adopters include Dropbox, Prisma, Gadget, Goldsky, Rivet, Tensorlake, HelixDB, ZeroFS, s2-lite. — [SlateDB GitHub](https://github.com/slatedb/slatedb)
- turbopuffer: object storage is the source of truth, with NVMe SSD cache for recently queried namespaces and memory cache for hot ones; any query node can serve any namespace, with routing for cache locality. Published benchmark (10M vectors, 768 dims): warm p50 14 ms, p90 17 ms, p99 27 ms; cold p50 874 ms, p90 1214 ms, p99 1686 ms. Cost basis: DRAM about $2/GB-month, SSD $0.08, S3 $0.02. — [turbopuffer architecture docs](https://turbopuffer.com/docs/architecture)
- turbopuffer targets at most three object-storage round trips for sub-second cold queries, and uses a centroid-based index (SPFresh) because graph indexes such as HNSW need many sequential round trips (the second point is from a secondary write-up). — [turbopuffer blog](https://turbopuffer.com/blog/turbopuffer); [jxnl.co write-up](https://jxnl.co/writing/2025/09/11/turbopuffer-object-storage-first-vector-database-architecture/)
- WarpStream: agents batch records from many topic-partitions into one object every 250 ms by default; about 400-600 ms p99 produce latency and under 1.5 s p99 end-to-end on S3 Standard. — [WarpStream write path docs](https://docs.warpstream.com/warpstream/overview/architecture/write-path); [WarpStream diskless Kafka guide](https://www.warpstream.com/diskless-kafka)
- On S3 Express One Zone WarpStream measured p99 produce 169 ms and median 105 ms, writing to multiple directory buckets and acknowledging on quorum to survive AZ loss. AWS cut S3 Express prices by 85% in April 2025. — [AWS Storage Blog: WarpStream on S3 Express](https://aws.amazon.com/blogs/storage/how-warpstream-enables-cost-effective-low-latency-streaming-with-amazon-s3-express-one-zone); [WarpStream S3 Express benchmark and TCO](https://www.warpstream.com/blog/warpstream-s3-express-one-zone-benchmark-and-total-cost-of-ownership)
- Neon/Lakebase position: reads are served from cache and "never touch object storage" on the hot path; the cost of a deeper tier is paid once. — [Neon: Lakebase Postgres reads never touch object storage](https://neon.com/blog/lakebase-postgres-reads-never-touch-object-storage)

### Inferences
- A single-writer-per-database design with manifest CAS on object storage removes the need for a consensus library in v1: fencing comes from If-None-Match, and durability from the object store. This fits "one small database per agent/session".
- Commit latency is the real trade: about 100-600 ms per durable commit on S3 unless a low-latency tier (S3 Express, local NVMe WAL with async upload, or a small quorum log as in Neon's safekeepers) is added. An agent database should expose this as an explicit durability knob, as SlateDB does.
- Index choice is constrained by storage: round-trip-bounded structures (centroid/IVF vector indexes, segment-based FTS, sorted runs) suit object storage; pointer-chasing structures (HNSW, deep B-trees) need to be fully cached locally.
- Scale-to-zero economics follow directly: an idle database is only S3 bytes at about $0.02/GB-month.

### Gaps
- TigerBeetle's storage approach (direct I/O, own LSM forest, storage fault model) was not sourced this session. It is not object-storage-native, so it belongs with section 5 on correctness rather than here.
- No SlateDB latency or request-cost benchmarks found.
- turbopuffer write-path latency, consistency model and namespace copy/branch features were not retrievable (host blocked).
- The original (2024) If-None-Match announcement date was not confirmed; only the November 2024 If-Match announcement was found.

## 3. Embedded versus server: SQLite, DuckDB, Turso's Rust rewrite, PGlite, chDB, WASM

### Takeaway
In-process engines remain the adoption wedge, and 2026 confirmed their strategic value: AWS bought the DuckDB team and Supabase bought Turso, the latter explicitly for agent databases. But Turso's Rust rewrite of SQLite is still pre-1.0 roughly two years after going all-in, which is the best available datapoint on how long a compatible embedded OLTP engine takes.

### Cited Findings
- Turso Database (Rust, in-process, SQLite-compatible) is the company's intended direction replacing libSQL, but the README states libSQL is production ready and Turso Database is not. Concurrent writes need MVCC mode with optimistic concurrency. — [tursodatabase/turso](https://github.com/tursodatabase/turso)
- The manual warns that many features "may not work, work incorrectly, and/or cause a panic". — [Turso manual](https://github.com/tursodatabase/turso/blob/main/docs/manual.md)
- Single-source, unverified: tursodb 0.8.3 released 12 Oct 2026, 0.9 pre-release from 15 Oct, with the `mvcc` journal mode still documented as not production-ready. — [issoh.co.jp article](https://www.issoh.co.jp/md/tech/12088)
- Supabase announced on 2 Oct 2026 that it is acquiring Turso "to build the database infrastructure for agentic AI", alongside a $150M raise led by GIC; terms undisclosed. — [Supabase blog](https://supabase.com/blog/supabase-is-acquiring-turso); [SiliconANGLE](https://siliconangle.com/2026/10/02/database-startup-supabase-raises-150m-acquires-turso/)
- DuckDB: first source code 2018, 0.1.0 on 27 Jun 2019, 1.0.0 on 3 Jun 2024 with a backward-compatible storage format as the headline. — [Announcing DuckDB 1.0.0](https://duckdb.org/2024/06/03/announcing-duckdb-100.html); [DuckDB release calendar](https://duckdb.org/docs/dev/release_calendar)
- AWS announced on 26 Aug 2026 that it is acquiring DuckLabs (DuckDB Labs, renamed May 2026); the 30-plus person team stays in Amsterdam, and DuckDB, DuckLake and Quack remain MIT under the non-profit DuckDB Foundation, which holds the IP. Terms undisclosed. — [About Amazon: AWS and DuckLabs](https://aboutamazon.com/news/company-news/aws-ducklabs); [GeekWire](https://geekwire.com/2026/amazon-acquires-ducklabs-adding-the-team-behind-duckdb-amid-broader-shakeup-in-cloud-data/); [Help Net Security](https://helpnetsecurity.com/2026/09/02/duckdb-aws-acquisition-open-source)
- PGlite: Postgres compiled to WASM at about 3 MB gzipped; fundamentally single-connection, and not reachable over TCP without a separate multiplexing server. — [PGlite docs](https://pglite.dev/docs/about); [electric-sql/pglite](https://github.com/electric-sql/pglite)
- DuckDB-WASM: single-threaded by default with multithreading experimental; extensions are fetched at runtime; currently based on DuckDB 1.4.1. — [duckdb/duckdb-wasm](https://github.com/duckdb/duckdb-wasm)
- chDB embeds the ClickHouse engine in-process; a 2026 review describes it as Python-focused and macOS/Linux only (secondary source). — [Kestra: embedded databases](https://kestra.io/blogs/embedded-databases)

### Inferences
- For agents, in-process means no provisioning, no network hop, no credentials, and a database that lives and dies with a sandbox. Both 2026 acquisitions and the Neon agent-creation figure point at "many small, short-lived databases" as the workload.
- WASM targets impose design constraints that must be decided up front: single-threaded execution, no mmap, async-only I/O, small binary. PGlite's single-connection limit shows what happens when a server engine is retrofitted.
- An engine that is embeddable first and gains a server and object-storage tier later (SQLite to libSQL to Turso; DuckDB to MotherDuck) is the proven path; the reverse is rare.

### Gaps
- No sourced numbers on SQLite's own design lessons or on Turso's line counts, contributor counts or SQLite-compatibility percentage.
- A Turso blog post titled "A new modern version of Postgres in Rust" appeared in results but I could not read it; its content is unknown.
- No download or usage statistics for PGlite or chDB in 2026.

## 4. Unifying relational, vector, full-text and graph indexes with transactional consistency

### Takeaway
Bolt-on secondary indexes break at the WAL and MVCC boundary: DuckDB's HNSW is not crash-safe, pgvector suffers filter-recall and MVCC-bloat problems, and ParadeDB had to rewrite Tantivy's storage onto Postgres blocks to get replication and concurrent writers. The lesson is that every index type must be a first-class participant in the engine's log, visibility and compaction.

### Cited Findings
- DuckDB `vss`: experimental; HNSW indexes are in-memory only by default, with persistence behind `hnsw_enable_experimental_persistence` because WAL recovery for custom indexes is not fully implemented; checkpoints re-serialise the entire index; deletes are only marked, requiring `PRAGMA hnsw_compact_index` or a rebuild. — [DuckDB vss docs](https://duckdb.org/docs/current/core_extensions/vss)
- pgvector: hard cap of 2,000 dimensions for HNSW/IVFFlat on `vector` (4,000 with `halfvec`); post-filtering can silently cut recall; iterative scans (0.8+) are opt-in and raise CPU, memory and tail latency; dead tuples from updates shrink the effective candidate pool. Sources are competitors (ClickHouse, ParadeDB), so treat magnitudes as unverified. — [ClickHouse: scaling pgvector](https://clickhouse.com/resources/engineering/scale-vector-search-postgres); [ParadeDB: pgvector limitations](https://www.paradedb.com/learn/postgresql/pgvector-limitations)
- ParadeDB `pg_search` (pgrx + Tantivy) moved the index onto Postgres 8 KB block storage in January 2025 to gain WAL integration and physical replication, and used Postgres MVCC controls to lift Tantivy's one-writer-per-index limit. Tantivy had to be modified because blocks cannot be memory-mapped. — [ParadeDB: block storage part one](https://paradedb.com/blog/block-storage-part-one)
- The 0.14.0 release reported about 5x faster indexing and about 20x higher write throughput after that change (vendor numbers). The index is an LSM of immutable segments. — [ParadeDB changelog 0.14.0](https://docs.paradedb.com/changelog/0.14.0); [ParadeDB architecture](https://docs.paradedb.com/welcome/architecture)
- TigerData's `pg_textsearch` took the opposite route: a BM25 engine built directly on Postgres pages with an LSM-inspired layout, rather than wrapping Tantivy. — [TigerData: pg_textsearch](https://www.tigerdata.com/blog/pg-textsearch-bm25-full-text-search-postgres)
- Kùzu: the MIT-licensed embedded graph database was archived in October 2025 with the note "Kuzu is working on something new"; the sponsor Kùzu Inc. walked away. — [The Register](https://www.theregister.com/2025/10/14/kuzudb_abandoned/)
- Secondary sources say Apple acquired the company; no primary confirmation found. Community forks: LadybugDB and RyuGraph; last upstream release 0.11.3. — [DBDB: LadybugDB](https://dbdb.io/db/ladybugdb); [RyuGraph](https://github.com/predictable-labs/ryugraph); [OneUptime guide, Aug 2026](https://oneuptime.com/blog/post/2026-08-12-kuzu-archived-pin-0-11-3-fork-or-migrate/markdown)
- SurrealDB (multi-model: document, graph, vector) admitted that an earlier benchmark round ran with fsync disabled for every engine; its 3.x round re-ran with fsync on and WAL flushed per commit. This followed public criticism that it was "sacrificing data durability to make benchmarks look better". — [SurrealDB 3.x by the numbers](https://surrealdb.com/blog/surrealdb-3-x-by-the-numbers); [Lobsters thread](https://lobsters.jakechampion.name/item/8tycd0)
- turbopuffer and LanceDB both combine vector and full-text search over object-storage-resident immutable segments; Google's customer page reports 90%+ cost reduction for vector plus full-text (vendor claim). — [Google Cloud: turbopuffer](https://cloud.google.com/customers/turbopuffer)

### Inferences
- What breaks, in order of frequency: (1) crash recovery of the secondary index, (2) visibility (index returns rows the transaction should not see, or filters cut recall), (3) single-writer assumptions inside borrowed libraries, (4) delete/update garbage degrading recall until a rebuild.
- A segment-based design solves most of these uniformly: if rows, vector index parts, FTS segments and adjacency lists are all immutable segments named in the same manifest, one atomic manifest swap commits all of them, and a snapshot or branch sees a consistent set of indexes for free. This is the Lance/turbopuffer shape, and it composes with section 1's branching.
- Graph is the weakest-evidenced model: the leading embedded graph engine was abandoned, and I found no sourced performance data for Apache AGE. Treating graph as adjacency indexes plus recursive queries over relational tables is lower risk than a separate graph storage model.
- Durability defaults are a reputational issue, not just a technical one (SurrealDB).

### Gaps
- No sourced findings on Apache AGE, the DuckDB `fts` extension's update behaviour, or pgvectorscale/DiskANN benchmarks.
- LanceDB's transactional semantics across table data and indexes (index lag, unindexed-fragment fallback) were not sourced.
- Whether Kùzu was acquired by Apple is unconfirmed by any primary source.

## 5. Correctness: DST, Jepsen, fuzzing, formal methods; minimum credible strategy

### Takeaway
Deterministic simulation testing (DST) built in from day one is now table stakes for a new engine, but the TigerBeetle Jepsen report shows it is not sufficient: components outside the simulator (query engine, client library) still had bugs. The credible minimum is DST plus differential testing against a reference engine plus an external black-box audit.

### Cited Findings
- Jepsen tested TigerBeetle 0.16.11 to 0.16.30 (report June 2025, funded by TigerBeetle) and found seven crashes, elevated latency during single-node failures, and requests retried forever; it criticised the client for turning definite failures into indefinite ones. — [Jepsen: TigerBeetle 0.16.11](https://jepsen.io/analyses/tigerbeetle-0.16.11)
- Jepsen found a correctness bug in TigerBeetle's query engine, a component covered by four separate fuzzers but not directly by the deterministic simulator. — [TigerBeetle: Fuzzer Blind Spots (Meet Jepsen!)](https://tigerbeetle.com/blog/2025-06-06-fuzzer-blind-spots-meet-jepsen/)
- A commentary says TigerBeetle otherwise appeared to meet its safety guarantees and that by 0.16.45 everything except indefinite retries was fixed. The exact safety classification of the query bug should be checked in the report. — [D. Tornow: Jepsen & TigerBeetle](https://dtornow.substack.com/p/jepsen-and-tigerbeetle)
- TigerBeetle's VOPR simulator is deterministic given a seed and Git commit, so failures reproduce exactly. — [TigerBeetle VOPR docs](https://docs.tigerbeetle.com/about/vopr)
- TigerBeetle's August 2026 post argues for protocol-aware DST: asserting invariants per replica (for example, if two replicas committed the same request their checksums must match), which black-box tools such as Jepsen or a deterministic hypervisor cannot see. — [TigerBeetle: Protocol-Aware DST](https://tigerbeetle.com/blog/2026-08-20-protocol-aware-dst)
- Turso's stack: native deterministic simulator, a collection of fuzzers, oracle-based differential testing against SQLite, a concurrency simulator, and extensive Antithesis runs. For MVCC, release notes list crash-recovery fault injection, Hermitage isolation tests and Elle. — [Turso: The Wonders of AI](https://turso.tech/blog/the-wonders-of-ai); [Turso 0.5.0](https://turso.tech/blog/turso-0.5.0)
- Turso ran a bounty of $1,000 per data-corruption bug for almost a year, requiring that the submitter extend the simulator to expose the bug; it retired the programme in 2026 because LLM-generated submissions made it too costly to run. — [Turso: The Wonders of AI](https://turso.tech/blog/the-wonders-of-ai); [Algora: Turso challenge](https://algora.io/challenges/turso)
- Turso published a post titled "How we used Quint to find over 10 bugs in SQLite" (formal specification language; title only, content not read). — [Turso blog](https://turso.tech/blog/how-we-used-quint-to-find-over-10-bugs-in-sqlite)
- Antithesis (deterministic hypervisor) raised a $105M Series A led by Jane Street on 3 Dec 2025 at a reported $525M valuation. A third-party estimate puts enterprise contracts at $20K to $100K+ per year, billed on CPU-hours. — [citybiz](https://www.citybiz.co/article/778993/jane-street-leads-antithesiss-105m-series-a/); [Sacra](https://sacra.com/c/antithesis/)
- Jepsen's August 2025 analysis of Capela (unreleased) reported twenty-two issues. A Jepsen report on ParticleDB 1.1.4 (date unconfirmed) said nearly every tested feature showed glaring errors, and that the vendor's claim of having run Jepsen's Postgres harness did not hold: the same harness failed immediately. — [Jepsen analyses index](https://jepsen.io/analyses); [HN thread](https://news.ycombinator.com/item?id=50320169)

### Inferences
- Minimum credible strategy for a small team, in build order:
  1. All I/O, time and randomness behind an interface from the first commit, single-threaded deterministic core, seed-reproducible simulator with fault injection (torn writes, lost fsync, object-store 412/500/timeouts, crash at any point).
  2. Model-based property tests: every operation checked against a trivial in-memory model, including snapshot and branch semantics.
  3. Differential SQL testing against SQLite/DuckDB/Postgres with sqllogictest corpora and query-equivalence fuzzing.
  4. Isolation checks with Hermitage and Elle once concurrent transactions exist.
  5. Antithesis or a Jepsen engagement before claiming production readiness.
- DST only covers what runs inside the simulator. Query engine, client libraries and extension indexes need their own oracles; the TigerBeetle result is the proof.
- Self-attested Jepsen results are worthless (ParticleDB); an independent report is the credential.
- LLMs have changed the economics on both sides: bug-finding is cheap enough that Turso's bounty became unaffordable, which also means a team can point agents at its own simulator continuously.

### Gaps
- SQLancer and its techniques (PQS, NoREC, TLP) were not sourced this session.
- No sourced material on FoundationDB's simulation history, or on TLA+ and P usage at AWS and elsewhere.
- No sourced lessons on Rust DST libraries (turmoil, madsim).
- The NATS 2.12.1 Jepsen findings (Dec 2025) and any 2026 Jepsen analyses were not retrievable (jepsen.io blocked).

## 6. Reuse versus build

### Takeaway
A small team can reuse the query layer (DataFusion/Arrow), SQL parsing, full-text (Tantivy), and object-store access, and should concentrate its own effort on storage, transactions, branching and the index/manifest integration. Borrowed libraries carry hidden assumptions (single writer, mmap, own file layout) that surface exactly at the transactional boundary.

### Cited Findings
- DataFusion is an Apache top-level project whose stated aim is to be the query engine of choice for new databases, dataframe libraries and streaming systems; listed users include InfluxDB, OpenObserve, Ballista, Synnada, Vortex and Xorq. — [DataFusion introduction](https://datafusion.apache.org/user-guide/introduction.html)
- Arroyo rebuilt its SQL engine on DataFusion and Arrow and reported 3x throughput, 20x faster startup and an 11x smaller image. — [InfluxData: DataFusion projects](https://www.influxdata.com/blog/7-datafusion-projects-influxdb/)
- "Until recently, building a database system meant building every component yourself" (the reuse argument). — [The New Stack: why startups bet on DataFusion](https://thenewstack.io/why-startups-are-betting-everything-on-apache-datafusion/)
- 2026 activity: DataFusion 53.0.0, a Java binding 0.1.0 (May 2026), and Datadog's open-source Distributed DataFusion. — [DataFusion Java 0.1.0](https://datafusion.apache.org/blog/output/2026/05/26/datafusion-java-0.1.0/); [Datadog: Distributed DataFusion](https://www.datadoghq.com/blog/engineering/distributed-datafusion.md)
- Tantivy reuse cost: ParadeDB had to change Tantivy's storage layer and writer model to fit Postgres blocks, WAL and MVCC (see section 4). — [ParadeDB: block storage part one](https://paradedb.com/blog/block-storage-part-one)
- SlateDB is reusable as an object-store-native KV layer with transactions and clones, Apache 2.0, already embedded by several database projects. — [SlateDB GitHub](https://github.com/slatedb/slatedb)
- redb, fjall and LMDB bindings are benchmarked together in an open YCSB-style harness, usable for local-tier selection. — [rust-storage-bench](https://awesome.ecosyste.ms/projects/github.com%2Fmarvin-j97%2Frust-storage-bench)

### Inferences
- Suggested split for a small team: reuse Arrow, DataFusion (planner and vectorised execution), sqlparser-rs, an object-store abstraction, and Lance or Vortex as the columnar file encoding; build the catalog/manifest, transaction and branch layer, WAL, compaction/GC, and the index lifecycle. Tantivy can be reused only if its directory abstraction is mapped onto the engine's own segments.
- DataFusion is OLAP-shaped (batch, columnar). It is a good fit for analytical and hybrid search queries but a poor fit for sub-millisecond point OLTP; a separate fast path for key lookups and small writes is needed.
- The DST requirement in section 5 constrains reuse: any dependency that spawns threads, reads the clock, or does its own I/O breaks determinism unless wrapped.

### Gaps
- Calcite, Substrait, OpenDAL, sqlparser-rs and openraft were not individually sourced this session.
- No sourced retrospective from InfluxDB 3 on the cost of its DataFusion-based rewrite.
- No sourced data on DataFusion binary size or WASM suitability, which matters for the embedded target.

## 7. Timelines, team sizes, funding, failure modes, wire compatibility, licensing

### Takeaway
Every credible from-scratch engine in the sample took four to seven years from first code to a stable or production release, with teams of roughly 8 to 30 engineers. The dominant 2025-2026 exit is acquisition by a platform (Databricks/Neon, AWS/DuckLabs, Supabase/Turso), and permissive licences with foundation-held IP have aged better than relicensing.

### Cited Findings

| System | First code | Stable/production | Team and funding | Source |
|---|---|---|---|---|
| DuckDB | 2018 | 1.0.0 on 3 Jun 2024 (about 6 years) | About 18-20 people around 2023, 30+ by 2026; no VC by choice, revenue from support and consulting; acquired by AWS Aug 2026 | [DuckDB 1.0](https://duckdb.org/2024/06/03/announcing-duckdb-100.html); [DuckDB Labs about](https://duckdblabs.com/about); [The Register 2023](https://www.theregister.com/2023/10/05/duckdb_labs_puts_limit_on_vc_funds/) |
| TigerBeetle | Spun out of Coil July 2020 | 0.15.3 "released for production" March 2024 (about 3.5-4 years) | $6.4M seed Jan 2023; $24M Series A Jul 2024; 8 employees at Series A; total over $30M | [TigerBeetle seed post](https://tigerbeetle.com/blog/2023-01-30-series-seed-announcement/); [TechCrunch 2024](https://techcrunch.com/2024/07/23/tigerbeetle-is-building-database-software-optimized-for-financial-transactions) |
| CedarDB | Umbra research since 2017 | Company spun out of TUM 2024; Community and Enterprise editions May 2025 (about 8 years of research lineage) | EUR 5.3M seed led by Amplify; 14 people in Oct 2026 | [CedarDB about](https://cedardb.com/about/); [Munich Startup](https://www.munich-startup.de/en/news/cedardb-secures-e5-3-million); [TechCrunch Oct 2026](https://techcrunch.com/2026/10/14/cedardb-wants-one-database-to-handle-both-transactions-and-analytics-as-ai-agents-raise-the-stakes/) |
| Turso (Rust rewrite) | Went "all in" on the rewrite (announcement post) | Still not production-ready in late 2026 | Acquired by Supabase Oct 2026 | [Turso: we will rewrite SQLite](https://turso.tech/blog/we-will-rewrite-sqlite-and-we-are-going-all-in); [tursodatabase/turso](https://github.com/tursodatabase/turso) |
| SurrealDB | n/a | 3.0 in Feb 2026, described as its most stable release | $44M total after a $23M Series A extension (Feb 2026) | [SurrealDB funding post](https://surrealdb.com/blog/surrealdb-raises-23m-series-a-extension-to-power-the-ai-native-database-era.md); [tech.eu](https://tech.eu/2026/02/17/surrealdb-secures-23m-and-launches-surrealdb-3-0-to-address-ai-agent-memory-challenges/) |
| LanceDB | n/a | n/a | $8M seed 2024; $30M Series A Jun 2025; $57.5M Series B 17 Nov 2026; $98.5M total; about 66 staff (Sep 2026, aggregator) | [citybiz](https://www.citybiz.co/article/937925/lancedb-raises-57-5m-series-b-to-scale-multimodal-ai-data-infrastructure/); [TechCrunch 2024](https://techcrunch.com/2024/05/15/lancedb-which-counts-midjourney-as-a-customer-is-building-databases-for-multimodal-ai) |
| Kùzu | n/a | Archived Oct 2025 | Sponsor abandoned the MIT project; community forks | [The Register](https://www.theregister.com/2025/10/14/kuzudb_abandoned/) |

- Dolt needed from 2021 (7-9x slower than MySQL) to December 2025 to reach sysbench parity, a four-to-five-year performance programme on top of the initial build. — [DoltHub 2021](https://dolthub.com/blog/2021-02-03-dolt-vs-mysql); [DoltHub Dec 2025](https://dolthub.com/blog/2025-12-04-dolt-is-as-fast-as-mysql/)
- Pavlo's "Databases in 2025" (4 Jan 2026) themes: continued Postgres dominance, MCP servers from nearly every vendor (with security concerns), MongoDB suing FerretDB, file-format competition, acquisitions, and the continued non-viability of GPU databases (Voltron's death, HeavyDB acquihire). Details come from secondary summaries because the post itself was unreachable. — [Pavlo: Databases in 2025](https://www.cs.cmu.edu/~pavlo/blog/2026/01/2025-databases-retrospective.html); [HN thread](https://news.ycombinator.com/item?id=46496103)
- Databricks bought Neon in May 2025 (secondary sources give about $1B; unverified against a primary source). — [dev.to: Databricks for AI engineering](https://dev.to/kubeden/databricks-for-ai-engineering-4h5a); [Databricks + Neon](https://www.databricks.com/blog/databricks-neon)
- Licensing outcomes: Redis moved from BSD to SSPL in March 2024, which triggered the Linux Foundation's Valkey fork (BSD-3); Redis 8 added AGPLv3 in May 2025. — [InfoQ](https://www.infoq.com/news/2025/05/redis-agpl-license)
- Percona measured Valkey at an average of 80 contributors in 2025 versus Redis's 42, and found 37.5% of Redis contributors (9 of 24) stopped after the fork. — [Percona: community erosion post licence change](https://www.percona.com/blog/community-erosion-post-license-change-quantifying-the-power-of-open-source/)
- DuckDB's structure (MIT code, IP held by a non-profit foundation) allowed the commercial team to be acquired with no licence change. — [Help Net Security](https://helpnetsecurity.com/2026/09/02/duckdb-aws-acquisition-open-source)
- MIT without a foundation did not protect Kùzu users from abandonment; it did allow forks. — [The Register](https://www.theregister.com/2025/10/14/kuzudb_abandoned/)

### Inferences
- Planning number: about 4-6 years and 8-30 engineers to a 1.0 that others trust with data, even when the founders are domain experts. Scope reduction (single-writer, embedded-first, reuse of DataFusion and an existing file format) is the only lever a small team has; section 8 covers whether agents are a second lever.
- Recurring failure modes visible in this sample: sponsor exit with no governance (Kùzu), credibility loss from benchmark and durability shortcuts (SurrealDB), relicensing that forks the community (Redis), and unverifiable correctness claims (ParticleDB). Postgres gravity is the background risk Pavlo keeps returning to.
- Compatibility as adoption strategy: Turso (SQLite file and SQL compatibility), Dolt (MySQL), Neon and CedarDB (Postgres) all borrowed an existing ecosystem. For agents the stronger argument is that models already write SQLite- and Postgres-dialect SQL well, so a compatible dialect and wire protocol cut integration cost to near zero.
- Licensing recommendation that the evidence supports: Apache-2.0 or MIT core with IP in a neutral foundation, monetised through a hosted service. Relicensing later is costly and rarely reversible in reputation terms.

### Gaps
- Pavlo's specific analyses of why database startups fail were not readable this session; the failure-mode list above is my inference from individual cases, not his taxonomy.
- No sourced evidence on Postgres wire-protocol compatibility pitfalls (for example, catalog emulation depth and driver quirks).
- SurrealDB's licence terms (BSL) and Elastic's AGPL outcome were not sourced.
- Acquisition prices for Neon, DuckLabs and Turso are unconfirmed or undisclosed.
- Founding dates and time-to-GA for SurrealDB and LanceDB were not sourced.

## 8. How well AI coding agents can build database internals in 2026

### Takeaway
By mid-2026 agent swarms can produce a SQL engine that passes a public conformance suite in hours for about $1K-$10K, when given a precise specification and a machine-checkable oracle. Nothing found shows agents delivering crash safety, file-format compatibility or performance unaided, which is exactly the part that takes humans years.

### Cited Findings
- Cursor (post dated 20 Jul 2026): an agent swarm rebuilt SQLite in Rust from the 835-page documentation alone, with SQLite's C source, test suite, binary and internet access withheld. Graded on sqllogictest, new-harness runs reached 73-85% within four hours (old harness: 11-77%) and every new configuration eventually reached 100%. — [pondero.ai summary](https://pondero.ai/news/2026-07-21-cursor-agent-swarm-sqlite/); [remio.ai summary](https://www.remio.ai/post/cursor-agent-swarm-reaches-80-test-pass-rate-building-sqlite-in-rust-through-tre)
- Same experiment: cost ranged from $1,339 (cheap planner/worker mix) to $10,565 (all frontier models) across four configurations; one configuration's output shrank from 64,305 to 9,908 lines; merge conflicts fell from over 70,000 to under 1,000. All figures are Cursor's own, reported via secondary write-ups, with no independent verification. — [packetnebula](https://packetnebula.com/articles/cursor-agent-swarm-sqlite-1339/); [yage.ai write-up](https://yage.ai/share/cursor-sqlite-harness-swarm-en-20260723.html)
- Critics' caveat: passing sqllogictest does not establish SQLite compatibility; file format, crash recovery and performance paths were not tested. — [pondero.ai summary](https://pondero.ai/news/2026-07-21-cursor-agent-swarm-sqlite/)
- An earlier (Feb 2026) small-swarm attempt using Claude, Codex and Gemini built a SQLite-like Rust engine with 282 passing AI-written unit tests that, by its author's account, would fail the official SQLite test suite. — [LessWrong: Building SQLite with a small swarm](https://www.lesswrong.com/posts/yXH8nwoBhwoyyBHdr/building-sqlite-with-a-small-swarm); [author's blog](https://kiankyars.github.io/machine_learning/2026/02/12/sqlite.html)
- DoltHub used a multi-agent orchestrator to build DoltLite, a SQLite fork with a prolly-tree storage backend, and then benchmarked it publicly (June 2026). — [daily.dev: A week in Gas Town](https://daily.dev/posts/a-week-in-gas-town-gptja6d9g.md); [DoltHub: How fast is DoltLite](https://dolthub.com/blog/2026-06-08-how-fast-is-doltlite/)
- Turso ships an AGENTS.md in its repository and retired its bug bounty because LLM-driven bug hunting became too cheap for submitters. — [Turso AGENTS.md](https://raw.githubusercontent.com/tursodatabase/turso/ed81dfc553cbb05789b398fbb6ffd8b6f3629829/AGENTS.md); [Turso: The Wonders of AI](https://turso.tech/blog/the-wonders-of-ai)

### Inferences
- Agent output quality tracks oracle quality. The February attempt had only self-written tests and failed real conformance; the July attempt had sqllogictest and reached 100%. So the build plan should create oracles before code: sqllogictest corpora, differential testing against SQLite/DuckDB/Postgres, the deterministic simulator, and model checkers for branch and snapshot semantics.
- This makes section 5's testing investment the enabling infrastructure for agent-built internals, not overhead. A DST harness with seed-reproducible failures is an ideal agent feedback loop.
- Realistic division of labour: agents for SQL surface area, function libraries, planner rules, protocol compatibility, bindings and test generation, where a reference implementation exists; humans for on-disk format, recovery protocol, concurrency control, invariants and performance architecture, where the specification is the hard part and mistakes are silent.
- Schedule implication: agents plausibly compress the breadth work (compatibility surface) from years to months, but the evidence does not support compressing the hardening period. Turso, with heavy agent use and DST, is still pre-production. A plan should assume a fast route to a feature-complete alpha and a long, test-driven route to trusted durability.
- Coordination, not generation, was Cursor's bottleneck (merge conflicts); module boundaries with narrow, stable interfaces should be designed for parallel agent work.

### Gaps
- Cursor's primary post was not read; all its figures are via secondary summaries.
- No documented case found of agents building a storage engine that then passed Jepsen, Antithesis or a crash-consistency suite.
- No performance comparisons of agent-built engines against SQLite except DoltLite, whose numbers I could not retrieve.
- No sourced data on how much of Turso's or other production engines' code is agent-written.
