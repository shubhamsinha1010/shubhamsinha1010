<p align="center">
  <a href="https://shubhamsinha1010.github.io/"><img src="assets/banner.png" width="100%" alt="Hi, I'm Shubham. I build search and data pipelines that keep up."></a>
</p>

<p align="center">
  <b>Python Backend &amp; AI Engineer</b> · 5+ years · Remote, India
</p>

<p align="center">
  <a href="https://shubhamsinha1010.github.io/"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://shubhamsinha1010.github.io/assets/Shubham_Resume.pdf"><b>Resume</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/shubham010/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:sinhashubham1911@gmail.com"><b>Email</b></a>
</p>

I work on search and data-heavy services at **Numerator**. Before that, I built payment features at **Inexture**. I care about code that stays correct when many things happen at once, and systems you can still understand at 2 a.m.

### Impact at work

| Result | What changed |
| ---: | :--- |
| **< 60 s** | for a database change to reach search, down from overnight ([case study](https://shubhamsinha1010.github.io/work/cdc-search-sync.html)) |
| **+25%** | more throughput on billion-row reporting queries |
| **+23%** | more accurate brand and category tagging ([case study](https://shubhamsinha1010.github.io/work/catalog-search.html)) |
| **50K / month** | UPI deposits through a flow I built for a crypto wallet with 19M+ users |

## Featured projects

### PulseSearch

Search over data that never stops changing. MySQL changes stream through Debezium and Kafka into Elasticsearch, which serves hybrid search and a RAG assistant that cites its sources.

<a href="https://shubhamsinha1010.github.io/work/pulsesearch.html"><img src="assets/pulsesearch.png" width="100%" alt="PulseSearch interface: hybrid search results for &quot;Science&quot; on the left, a live stream of database changes on the right"></a>

- **Fresh:** a change is searchable in 1.1 s at p50 and 2.0 s at p95, measured on my laptop with about 38k documents.
- **Correct:** version checks reject stale events, and a 100K-event replay produced zero duplicates.
- **Resilient:** bad messages go to a dead-letter queue, so they don't block the stream.

[Case study](https://shubhamsinha1010.github.io/work/pulsesearch.html) · [Code](https://github.com/shubhamsinha1010/pulsesearch-cdc-rag) · [Architecture wiki](https://deepwiki.com/shubhamsinha1010/pulsesearch-cdc-rag)

### Incident Commander

An on-call assistant built on LangGraph. Four agents investigate an alert in parallel, a planner proposes a fix, and nothing risky runs until an engineer approves it. It found the root cause in 8 of 10 simulated incidents.

[Case study](https://shubhamsinha1010.github.io/work/incident-commander.html) · [Code](https://github.com/shubhamsinha1010/Incident-Commander)

### CricLot

A live cricket auction app where the server controls the clock, the budgets and the squads. In a load test with 50 connected screens, each one got every bid within 16 ms of the first (p95).

[Case study](https://shubhamsinha1010.github.io/work/criclot.html) · [Code](https://github.com/shubhamsinha1010/CricLot)

### Also worth a look

- **[arena-onsale](https://github.com/shubhamsinha1010/arena-onsale):** a ticket sale backend with a waiting room, seat holds and idempotent payments, designed never to oversell.
- **[agent-loop](https://github.com/shubhamsinha1010/agent-loop):** an LLM agent built from scratch, with no framework. The core loop is about 100 lines of Python.
- **[double-payment-example](https://github.com/shubhamsinha1010/double-payment-example):** how to stop double bookings and double payments with idempotency keys and database constraints.

## Toolbox

| Area | Tools |
| :--- | :--- |
| **Backend** | Python, Django, FastAPI, Celery, PostgreSQL, MySQL, Redis |
| **Search and streaming** | Elasticsearch, Kafka, Debezium, RabbitMQ |
| **AI** | LangGraph, LangChain, Hugging Face, spaCy, RAG |
| **Cloud and delivery** | AWS, Terraform, Docker, Kubernetes, GitHub Actions, Grafana, Prometheus |

---

<p align="center">
  Open to <b>backend and AI engineer</b> roles. <a href="mailto:sinhashubham1911@gmail.com">Email me</a>, I usually reply within a day.
</p>
