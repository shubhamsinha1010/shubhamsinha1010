<h1 align="center">Hi, I'm Shubham Sinha 👋</h1>

<p align="center">
  <b>Python Backend &amp; AI Engineer</b><br/>
  I build systems that <b>search, sync &amp; scale</b>.
</p>

<p align="center">
  <a href="https://shubhamsinha1010.github.io/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/shubham010/">LinkedIn</a> ·
  <a href="mailto:sinhashubham1911@gmail.com">Email</a> ·
  <a href="https://shubhamsinha1010.github.io/assets/Shubham_Resume.pdf">Resume</a>
</p>

---

### About

Python backend &amp; AI engineer with **5+ years** building fast APIs, search infrastructure, and real-time data pipelines — and shipping ML into products, from catalog classification to RAG.

I care about correctness under concurrency, tight types, and systems you can reason about at 2am.

```text
50%   higher analytical throughput on a billion-row store
<60s  MySQL → Elasticsearch sync via CDC (from ~12h reindexes)
19M+  users served on payments infrastructure
```

**Currently**
- **At Numerator:** scaling analytical query paths and running a Django REST + Elasticsearch service
- **Outside work:** building PulseSearch — CDC, hybrid retrieval, grounded RAG, and observability

---

### Featured: PulseSearch

Real-time search over a continuously changing MySQL dataset — CDC-driven indexing, hybrid BM25 + vector retrieval (RRF), and grounded RAG with measurable SLOs.

[Case study](https://shubhamsinha1010.github.io/work/pulsesearch.html) · [Source](https://github.com/shubhamsinha1010/pulsesearch-cdc-rag) · [DeepWiki](https://deepwiki.com/shubhamsinha1010/pulsesearch-cdc-rag)

```mermaid
flowchart LR
  MySQL[("MySQL")] --> Debezium[Debezium]
  Debezium --> Kafka[Kafka]
  Kafka --> Worker[Sync worker]
  Worker --> ES[("Elasticsearch")]
  ES --> RRF[BM25 + kNN → RRF]
  RRF --> RAG[Grounded RAG]
  Kafka -.-> DLQ[DLQ / replay]
```

**Why these choices**

| Decision | Why |
| --- | --- |
| Debezium | Capture DB changes without changing application writes |
| Kafka | Durable, replayable event stream |
| Elasticsearch | Low-latency lexical + vector retrieval |
| App-level RRF | Fuse BM25 + kNN without a paid Elastic tier; ranking stays explicit |
| Version guards | Reject stale/out-of-order CDC mutations (`external_gte`) |
| DLQ | Isolate poison messages without wedging the pipeline |

**Failure modes I designed for**

| Scenario | Behavior |
| --- | --- |
| Duplicate CDC event | Idempotent, version-guarded upsert |
| Out-of-order event | Stale mutation rejected |
| Elasticsearch down | Kafka retains events for replay |
| Consumer crash | Resume without silently dropping work |
| Poison message | Routed to DLQ |
| LLM unavailable | Extractive RAG fallback so the endpoint stays demonstrable |

**Performance** *(local Docker/Colima laptop demo, ~38k Wikipedia change docs — not cloud prod)*

| Metric | Result |
| --- | --- |
| CDC → Elasticsearch | p50 **1.1s** / p95 **2.0s** |
| Search p50 | **310 ms** (hybrid, warm) |
| Search p95 | **1.6 s** (hybrid, warm) |
| Index throughput | **~5 events/s** (peak ~6/s) |
| RAG latency | **~0.8–1.0 s** |
| Replay throughput | **~4–6 events/s** *(same pipeline rate)* |

BM25-only is much cheaper (p50 ~27 ms); hybrid cost is mostly query embedding. Pipeline keeps up (ingest ≈ CDC ≈ index, DLQ ~0).

---

### Other projects

| Project | What it is |
| --- | --- |
| **[CricLot](https://github.com/shubhamsinha1010/CricLot)** · [case study](https://shubhamsinha1010.github.io/work/criclot.html) | Live cricket auction platform — server-authoritative bidding over WebSockets across host / team / display consoles |
| **[Catalog Search](https://shubhamsinha1010.github.io/work/catalog-search.html)** | Product search where a Hugging Face classifier auto-lands new products under the right facets on ingest (+23% attribution) |
| **[CDC Search Sync](https://shubhamsinha1010.github.io/work/cdc-search-sync.html)** | Replaced overnight reindexes with idempotent, replayable near-real-time MySQL → Elasticsearch sync |

---

### Engineering focus

| Area | Tools |
| --- | --- |
| Distributed systems | Kafka · Debezium · Celery · WebSockets |
| Search & retrieval | Elasticsearch · BM25 · Vector kNN · RRF · RAG |
| Backend | Python · FastAPI · Django · PostgreSQL · MySQL |
| AI / ML | Hugging Face · Transformers · spaCy · LLMs |
| Delivery | Docker · AWS · Terraform · Prometheus · Grafana |

---

<p align="center">
  Open to <b>Python backend &amp; AI engineer</b> roles — I usually reply within a day.
</p>
